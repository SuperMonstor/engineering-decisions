# Two-Phase Search: Admission vs Verification

Separate "could this be relevant?" from "is this the action?" Two different confidence requirements, two different algorithms.

---

## Context

**The problem:** A single-pass search conflates two distinct problems:

1. **Admission** — "Could this frame be relevant?" (High threshold = miss results)
2. **Verification** — "Is this actually the action?" (Low threshold = return noise)

Combining them forces a single confidence cutoff. Too high? You miss results. Too low? You drown the user in false positives.

**Example:** User searches "person holding a cup."
- Frame where person touches cup briefly (100ms): CLIP + spatial proximity says "maybe holding"
- Frame where person grips cup steadily for 2+ seconds: CLIP + persistence + motion coupling says "definitely holding"

A single threshold either catches both (noisy) or misses the brief touch (incomplete recall).

**The constraint:** Users prefer false positives over false negatives. They skim past noise in seconds; missing a result wastes minutes.

---

## Options Considered

### Option 1: Single-Phase, High-Precision Verification

Run verification (temporal signals, attribute matching, motion coupling) on all frames before returning results.

- Confidence threshold: "Must prove the action is real"
- All results are high-quality

**Pros:**
- No noise in results
- Simple mental model

**Cons:**
- Misses borderline cases (briefly touched cup, momentary action)
- Latency: Must run temporal verification on all candidates (3-10s per video)
- Recall collapses; users miss relevant moments
- For static queries (no action), temporal verification is wasted

**Status:** Rejected

---

### Option 2: Single-Phase, High-Recall Admission

Run only CLIP + attribute matching on all frames. No verification.

- Confidence threshold: "Visually similar + attributes match"
- Fast, high recall

**Pros:**
- Fast (CLIP search is 1-2s)
- High recall (catch everything)
- No missed results

**Cons:**
- Noisy results
- "Person with cup" returns frames where person is nearby but not holding
- "Walking" returns frames where person is stationary but walking past an object
- User drowns in false positives
- No signal for temporal coherence

**Status:** Rejected

---

### Option 3: Two-Phase with Clear Separation

**Phase 1 (Admission):** CLIP + attribute matching. High recall, acceptable noise.
- Goal: "Could this be relevant?"
- Confidence threshold: Lower (catch more)
- Cost: 1-2s per query

**Phase 2 (Verification):** Temporal signals (persistence, motion coupling, proximity) only for action queries.
- Goal: "Is this the action?"
- Confidence threshold: Higher (only confirmed actions)
- Cost: 3-10s, but only for action verbs
- Automatically skipped for static queries ("blonde woman", "person at table")

**Pros:**
- Clear separation of concerns
- Phase 1 returns results immediately (searchable)
- Phase 2 re-ranks results that need verification
- Static queries fast (no Phase 2)
- High recall + reasonable precision

**Cons:**
- More complex state management (two scoring systems)
- Requires action detection (parse query for verbs)
- Results change as Phase 2 completes (must handle gracefully)

**Status:** Chosen

---

## Decision

Implement two-phase search:

**Phase 1:** CLIP embeddings + attribute matching (gender, age, hair color). High recall.
- Latency: 1-2s
- Scoring: `clip_similarity × attribute_match_score`
- Runs on all queries
- Returns results immediately

**Phase 2:** Temporal verification (persistence, motion coupling, proximity) for action verbs only.
- Latency: 3-10s per action query
- Scoring: `clip_similarity × attribute_match_score × temporal_signal_score`
- Re-ranks existing results; never hard-discards
- Skipped for static queries

Action verbs trigger Phase 2:
- Person-object: hold, carry, pick up, lift, push, pull, throw, drop
- Person motion: walk, run, jump, sit down, stand up
- Person-person: hug, shake hands, talk to, wave at

---

## Why This Fits the Constraints

**Recall-first philosophy:**
- Phase 1 is intentionally noisy; catches borderline cases
- Phase 2 refines, doesn't exclude
- Missing a result is worse than returning noise

**Latency:**
- Static queries: ~1-2s (Phase 1 only)
- Action queries: ~4-12s (Phase 1 + Phase 2)
- Acceptable tradeoff: Users wait longer for actions because verification has value

**Separation of concerns:**
- CLIP handles visual similarity (good at it)
- Attributes handle categorical filtering (fast, effective)
- Temporal signals handle coherence (slow but accurate for actions)
- Each phase answers one question well

**Graceful degradation:**
- Phase 1 works alone (search works without Phase 2)
- Phase 2 improves results, doesn't break without it
- User sees Phase 1 results while Phase 2 runs

---

## Tradeoffs

### What We Accept

- **Noise in Phase 1 results** — "Person with cup" includes frames where person is near cup but not holding
  - Trade: Better than missing the moment they pick it up
  - Mitigated by Phase 2 for action queries

- **Latency increase for actions** — Phase 2 adds 3-10 seconds
  - Trade: Accuracy for actions worth the wait
  - Static queries unaffected (1-2s)

- **Action detection must work** — Requires parsing query for verbs
  - Trade: Graceful fallback (if no verb detected, skip Phase 2)
  - Not perfect (might miss action queries without explicit verbs, e.g., "chase scene")

- **Result re-ranking during search** — Phase 2 may reorder top results
  - Trade: Acceptable if results don't drastically change
  - Mitigated by only re-ranking within current batch (append-only invariant)

### What We Give Up

- **Unified scoring system** — Can't use single formula for all queries
- **Deterministic results** — Results differ before/after Phase 2 completes
- **Simplicity** — More code, more state to track

---

## Failure Modes

**How this can break:**

1. **Action detection misses real action queries**
   - User searches "person running down street" but no parser detects "running"
   - Detection: No Phase 2 triggered for action-heavy query
   - Result: Missing temporal verification for coherent action
   - Mitigation: Explicit verb list; expand as needed

2. **Temporal signals are too strict**
   - Catches only "obvious" actions (holding for 2+ seconds)
   - Misses fast/subtle actions (briefly touches, quick hand movements)
   - Detection: User reports missing results for fast actions
   - Mitigation: Lower temporal thresholds (persistence < 50%, motion coupling < 0.6)

3. **Phase 1 recall is too loose**
   - Drowns user in irrelevant results
   - Detection: Users report "too much noise in results"
   - Mitigation: Raise attribute match score; stricter CLIP similarity cutoff

4. **Phase 2 latency is unacceptable**
   - Burst sampling + temporal computation takes >15s
   - User leaves search
   - Detection: Monitor Phase 2 latency; set timeout
   - Mitigation: Async Phase 2 (show Phase 1, update with Phase 2 in background)

---

## Evolution Path

### Current
- Synchronous Phase 2 (user waits 3-10s for action verification)
- Single batch of results re-ranked

### Near Term
- Asynchronous Phase 2 (show Phase 1 immediately, Phase 2 updates in background)
- User sees results improve as Phase 2 completes per batch
- Requires session state management + client-side re-ranking

### Later
- Incremental Phase 2 (verify results as user scrolls, not all at once)
- Progressive disclosure: Top 10 results verified immediately, rest verified on-demand
- Temporal signals cached (don't re-compute on repeated queries)

### Alternative (Deferred)
- ML-based verification: Train model to predict "is this action real?" from burst frames
- Learn from user interactions (which results they click)
- Replace heuristic signals with learned scores
