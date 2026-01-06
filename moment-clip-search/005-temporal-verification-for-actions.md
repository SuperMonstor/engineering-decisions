# Temporal Verification for Actions

Only run Phase 2 for queries with action verbs. Use burst sampling and temporal signals to confirm sustained actions.

---

## Context

**The problem:** CLIP embeddings are frame-level visual similarity. They don't distinguish:
- "Person holding cup for 2 seconds" (action)
- "Person briefly touches cup" (incidental contact)
- "Cup near person, person walking past" (proximity, not interaction)

All three might have high CLIP similarity ("person", "cup", "holding").

**Example:** Query "person holding a cup"
- Phase 1 (CLIP): Returns all frames with person + cup in similar spatial arrangement
- Some frames: Person grips cup, moves hand smoothly (confident holding)
- Some frames: Person's hand passes cup (contact only, not holding)
- Some frames: Person stands next to cup without touching (false positive)

CLIP can't distinguish these. You need temporal coherence.

**The constraint:** Temporal verification is expensive. For every action query, burst-sample 6-7 frames around each candidate (6+ frames × Qdrant search cost × attribute detection cost = 3-10s per query). Running it on all queries would slow search to 5+ seconds always.

**What would break if we got it wrong:**
- Skip Phase 2 entirely: Noisy results for action queries ("person holding" includes false positives)
- Run Phase 2 on all queries: All searches slow (including static queries like "blonde woman")

---

## Options Considered

### Option 1: Run Phase 2 on All Queries

Burst-sample and verify temporal signals for every result.

**Pros:**
- Consistent verification across query types
- All results verified for coherence

**Cons:**
- Adds 3-10s to every search (even static queries)
- "Blonde woman" doesn't need temporal verification (attribute is per-frame)
- Wasteful: Most static queries don't benefit from temporal signals
- Latency unacceptable for simple queries

**Status:** Rejected

---

### Option 2: Skip Phase 2 Entirely

Only use CLIP + attributes for all queries.

**Pros:**
- Fast (1-2s for all queries)

**Cons:**
- Action queries are noisy (can't distinguish sustained actions from brief contact)
- User can't reliably search for "person holding" (too many false positives)
- Temporal information is lost

**Status:** Rejected

---

### Option 3: Query-Based Gating

Only run Phase 2 for queries detected as containing action verbs.

**Action verb triggers Phase 2:**
- Person-object: hold, carry, pick up, lift, push, pull, throw, drop, put down
- Person motion: walk, run, jump, sit down, stand up
- Person-person: hug, shake hands, talk to, wave at

**Static queries skip Phase 2:**
- Attributes: "blonde woman", "person with glasses"
- Objects: "cup", "laptop", "person at table"
- States: "person sleeping", "person laughing"

**Pros:**
- Fast static queries (1-2s)
- Action queries get verification (3-10s worth the extra accuracy)
- Natural split (actions need temporal coherence, attributes don't)

**Cons:**
- Requires query parsing (detect verbs)
- False negatives: Action queries without explicit verbs ("chase scene")
- False positives: Static queries with action words ("person holding still")

**Status:** Chosen

---

## Decision

**Implementation:**

1. Parse query for action verbs (explicit list)
2. If no action verb found: Run Phase 1 only, return results
3. If action verb found: Run Phase 1, then Phase 2

**Phase 2 process:**
```
For each candidate frame from Phase 1:
  1. Sample burst: 6-7 frames around candidate (±3 seconds)
  2. Detect attributes in each frame
  3. Compute temporal signals:
     - Persistence: Is entity present in ≥N frames?
     - Motion coupling: Do entities move together?
     - Proximity: Do entities stay close?
  4. Apply negative signals (down-rank, never discard):
     - Table detected → holding confidence × 0.7
     - Seated posture → running confidence × 0.1
  5. Re-score: confidence = clip × attribute × temporal_signals
  6. Re-rank within current batch (append-only: don't insert older results)
```

**Burst sampling:** ±3 seconds (6-7 frames at typical 30fps) captures sustained actions while staying focused.

**Temporal signals:**

| Signal | Computation | Meaning |
|--------|-----------|---------|
| **Persistence** | count(entity_present) / total_frames | Is the entity consistently visible? |
| **Motion coupling** | count(entity_velocity_aligned > 0.7) / valid_frames | Do entities move together? |
| **Proximity** | count(distance < 0.6×object_size) / valid_frames | Do entities stay close? |

**Negative signals:** Down-rank rather than hard-filter.
- "Table in frame" → Reduce holding confidence (can hold over table)
- "Seated posture" → Reduce walking confidence (can sit while talking)

---

## Why This Fits the Constraints

**Latency balance:**
- Static queries: 1-2s (no Phase 2)
- Action queries: 4-12s (Phase 2 cost worth it)
- Users expect action queries to be slower

**Action detection is reliable:**
- Explicit verb list is maintainable
- Common actions covered: hold, carry, walk, run, sit, stand, throw, pick up
- Graceful fallback: If no verb detected, skip Phase 2 (still works, less accurate)

**Temporal signals are appropriate:**
- Persistence: Filters single-frame coincidences
- Motion coupling: Distinguishes "carrying" (together) from "walking past" (independent)
- Proximity: Required for "holding", "using", "sitting on"

**Soft signals don't over-constrain:**
- Down-rank instead of discard
- "Person at table while holding cup" still returned (just lower score)
- Exceptions emerge from signal combinations, not hard rules

---

## Tradeoffs

### What We Accept

- **Action parsing isn't perfect** — "Chase scene" doesn't trigger Phase 2 (no verb)
  - Trade: Simple verb list vs. robust NLP
  - Acceptable: Can expand verb list; most common actions covered

- **Temporal signals are heuristic** — 0.7 motion coupling threshold is a guess
  - Trade: Tunable heuristics vs. learned model
  - Acceptable for MVP; can improve with more data

- **Burst sampling misses long actions** — 6-second burst might not capture 30-second action
  - Trade: Local verification vs. full timeline
  - Acceptable: If action lasts >6s, should be present in multiple frames (persistent)

- **Negative signals are broad strokes** — "Table → 0.7× confidence" applies to all scenarios
  - Trade: Broad rule vs. scenario-specific adjustment
  - Acceptable: Soft signals don't break recall; users see results anyway

### What We Give Up

- **Perfect recall for all action queries** — Some actions won't have explicit verbs (visual-only queries)
- **Sub-second action detection** — Burst sampling captures seconds-long actions, not milliseconds
- **Complex reasoning** — Can't distinguish "holding still" from "holding while moving"

---

## Failure Modes

**How this can break:**

1. **Temporal signal thresholds are too strict**
   - Persistence < 90%: Filters valid holding (hand briefly leaves cup)
   - Motion coupling < 0.7: Misses "carrying while turning"
   - Result: Action queries return too few results
   - Detection: User reports missing results for valid actions
   - Mitigation: Lower thresholds (persistence 50%, motion coupling 0.5)

2. **Negative signals are too aggressive**
   - "Table detected → 0.7×": Drops holding_confidence too much
   - Result: Holding actions near table ranked below walking-past
   - Detection: Spot-check results; compare Phase 1 vs. Phase 2 scores
   - Mitigation: Adjust multiplier (0.8× instead of 0.7×)

3. **Action parsing is too loose**
   - "Person standing" triggers Phase 2 (false positive "standing" verb)
   - "Person running away from danger" → Phase 2 for "running"
   - Result: Static queries unnecessarily slow
   - Detection: Monitor Phase 2 latency distribution
   - Mitigation: Require confidence threshold for verb detection (NLP score > 0.8)

4. **Burst sampling misses context**
   - ±3s window is too small for longer actions
   - 30-second handshake only sampled at 5-second mark
   - Result: Temporal signals say "not persistent" (misses beginning/end)
   - Detection: User reports false negatives for long actions
   - Mitigation: Adaptive burst size (increase for slow-motion queries)

5. **Attribute detection fails in burst frames**
   - Face detection in burst frames is lower quality (different angles)
   - Result: Temporal signals unreliable
   - Detection: Confidence scores in burst window vary wildly
   - Mitigation: Require minimum confidence for attributes in burst

---

## Evolution Path

### Current
- Fixed verb list (hold, carry, walk, run, etc.)
- Fixed burst size (±3s, 6-7 frames)
- Fixed thresholds (persistence, motion coupling, proximity)
- Fixed negative signal multipliers (0.7, 0.1)

### Near Term
- Expose thresholds as config (tune per video type)
- Adaptive burst size (longer for slow-motion videos)
- Confidence-based action detection (require NLP score)

### Later
- Learn verb list from user interactions (which queries get Phase 2)
- ML-based temporal verification (learn signals from labeled data)
- Contextual negative signals (different multipliers for different scenarios)

### Alternative (Deferred)
- Phase 1.5: Lightweight pre-verification (fast temporal check before full Phase 2)
  - Check persistence only; skip motion coupling + proximity
  - Separate wheat from chaff without full burst-sample cost
  - Then run full Phase 2 on candidates that pass
