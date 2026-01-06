# Signals, Not Rules

Use soft signals to adjust confidence, not hard rules to exclude results.

---

## Context

**The problem:** Users search "person holding cup". You want to filter out obvious false positives:

- Cup on table, person at table (proximity but no holding)
- Person carrying bag with cup inside (possession but not holding)
- Person seated at table with cup (contact but not action)

**Two possible approaches:**

1. **Hard rules:** "If table detected, exclude result." "If seated, exclude holding."
2. **Soft signals:** "If table detected, reduce holding confidence by 30%."

**The constraint:** Every hard rule has exceptions. Person can hold cup *over* table. Person can hold cup *while* seated.

**What would break if we got it wrong:**
- Too many hard rules: Break recall (exclude valid results)
- No rules: Noisy results (include too many false positives)
- Hard rules that don't account for exceptions: Miss real moments

---

## Options Considered

### Option 1: Hard Rules (Rule-Based Filtering)

Define explicit rules that exclude results:

```python
if table_detected and query == "holding":
  return False  # Exclude

if seated_posture and query == "walking":
  return False  # Exclude

if person_far_away and query == "interaction":
  return False  # Exclude
```

**Pros:**
- Clear, deterministic
- Easy to explain ("if X, then not Y")
- Prevents obvious false positives

**Cons:**
- Every rule has exceptions
  - "Holding over table" — valid (person can hold cup while reaching across table)
  - "Holding while seated" — valid (person can hold cup at dining table)
  - "Person far away doing interaction" — valid (can wave at someone across room)
- Rules proliferate: Need exception for each exception
  - Rule: "If seated, exclude walking"
  - Exception: "Unless person gets up from seated position"
  - Meta-exception: "Unless seated and moving in chair"
- Hard cutoff: Result either included or excluded (no nuance)
- Brittle: New video type breaks rules

**Status:** Rejected

---

### Option 2: Soft Signals (Confidence Adjustment)

Detect conditions, adjust confidence without hard exclusion:

```python
confidence = clip_similarity × attribute_score × temporal_score

# Negative signals reduce, not exclude
if table_detected:
  confidence *= 0.7  # Reduce, don't exclude

if seated_posture:
  confidence *= 0.3  # Strong signal, but not impossible

if person_far_away:
  confidence *= 0.5  # Less likely, but possible
```

**Pros:**
- Handles exceptions naturally (reduce confidence, not exclude)
- "Holding over table" still returned, just lower-ranked
- "Holding while seated" still returned, just lower-ranked
- No proliferation of rules
- Graceful degradation (wrong signal = lower score, not missing result)
- Recoverable: User can scroll past low-confidence results

**Cons:**
- Less deterministic (tuning multipliers is heuristic)
- Requires thresholds (when is result ranked too low?)
- Doesn't prevent all noise

**Status:** Chosen

---

## Decision

**Use soft signals to adjust confidence. Never hard-exclude.**

**Pattern:**

```python
confidence = base_score

# Positive signals: Boost confidence
if has_attribute_match:
  confidence *= 1.2

if has_temporal_persistence:
  confidence *= 1.1

# Negative signals: Reduce confidence
if negative_context_detected:
  confidence *= 0.7

if conflicting_action_detected:
  confidence *= 0.3

# Never exclude; always return results ranked by confidence
return results.sort_by(confidence).take(top_N)
```

**Negative signal examples:**

| Signal | Query | Adjustment | Reasoning |
|--------|-------|-----------|-----------|
| Table in frame | "person holding" | ×0.7 | Reduces confidence, but person can hold over table |
| Seated posture | "person walking" | ×0.1 | Strongly reduces (unlikely), but not impossible |
| Person far away | "person interaction" | ×0.5 | Possible but less likely interaction |
| No motion | "person running" | ×0.4 | Running implies motion; no motion is unlikely |
| Hands obscured | "person holding" | ×0.8 | Can't see hands clearly; reduces confidence |

**Key principle:** Signals inform ranking, never determine inclusion.

---

## Why This Fits the Constraints

**Recall-first philosophy:**
- No hard cutoffs = high recall
- Users miss results less often
- False positives ranked low (users skip them easily)

**Exception handling:**
- Every exception covered implicitly (soft score handles it)
- No need for explicit exception rules
- New edge cases auto-handled (just lower ranked)

**Graceful degradation:**
- Partially reliable signals OK (might reduce confidence incorrectly)
- Result still returned, just ranked lower
- User can judge and click anyway

**Flexibility:**
- Easy to add new signals (just another multiplier)
- Easy to tune (adjust multiplier if too aggressive)
- Can learn from data (adjust multipliers based on user clicks)

---

## Tradeoffs

### What We Accept

- **Noise in results** — Low-confidence false positives get ranked low but still returned
  - Trade: Recall > precision
  - Acceptable: Users skim past noise easily; missing a result is worse

- **Tuning multipliers is heuristic** — 0.7, 0.3, 0.1 are educated guesses
  - Trade: Simple heuristics vs. learned thresholds
  - Acceptable: Can tune over time based on user feedback

- **Signal combinations unclear** — What if multiple negative signals apply?
  - Trade: Simple multiplication vs. complex weighting
  - Acceptable: Multipliers are independent; order doesn't matter

- **No hard guarantees** — Can't promise "no false positives above rank 10"
  - Trade: Flexibility vs. precision guarantees
  - Acceptable for personal archive (no strict SLA)

### What We Give Up

- **Determinism** — Can't predict exact ranking without running inference
- **Hard quality thresholds** — No way to say "only return if confidence > X"
- **Simplicity in explanation** — "If table, then not holding" is simpler than "×0.7 multiplier"

---

## Failure Modes

**How this can break:**

1. **Signal multipliers are wrong**
   - Table × 0.7 is too aggressive (excludes valid results by ranking them low)
   - Result: User searches "person holding cup", sees mostly noise at top
   - Detection: Users report "results don't match my query"
   - Mitigation: Increase multiplier (0.8, 0.9); calibrate to user feedback

2. **Multiple negative signals stack incorrectly**
   - "Table in frame" (×0.7) AND "hands obscured" (×0.8) = ×0.56
   - Might rank too low (user never sees result)
   - Detection: Spot-check results; verify ranking distribution
   - Mitigation: Use min() instead of multiplication (cap reduction to hardest signal)

3. **Signal is too unreliable**
   - Face detection says "seated" but person is actually standing (detection error)
   - Confidence incorrectly reduced
   - Detection: Validate signal accuracy on test set
   - Mitigation: Lower signal weight; require high confidence before applying

4. **Conflicting signals**
   - CLIP says "high confidence" but temporal signal says "no persistence"
   - ×0.3 multiplier reduces confidence, conflicts with high CLIP score
   - Result: Conflicting signals confuse ranking
   - Detection: Monitor score distribution; identify inversions
   - Mitigation: Change multiplication to max(temporal, clip) instead of product

5. **Signal doesn't generalize across content**
   - "Person far away" signal (×0.5) works for sports videos
   - Breaks for surveillance footage (person at end of hallway is far but normal)
   - Result: Surveillance results ranked low incorrectly
   - Detection: Per-content type testing
   - Mitigation: Adaptive signals (adjust multiplier by detected content type)

---

## Evolution Path

### Current
- Fixed multipliers (0.7, 0.3, 0.1, etc.)
- Deterministic application (if signal detected, apply multiplier)

### Near Term
- Signal confidence threshold
  - Only apply multiplier if signal detected with high confidence
  - Example: Only apply "seated" signal if pose confidence > 0.8
  - Avoids cascading errors from unreliable signals

- Signal weighting per query
  - Different multipliers for different query types
  - "Person holding": Table signal ×0.7, Motion signal ×0.5
  - "Person sitting": Seated signal (no reduction)

### Later
- Learn multipliers from data
  - Track which results users clicked on
  - Adjust multipliers to maximize click-through rate
  - Per-content-type learning

- Compositional signals
  - Combine signals into higher-level understanding
  - "Table + seated + cup" = "drinking" (not "holding")
  - Use signal combinations to refine interpretation

### Alternative (Deferred)
- Hard rules for extreme cases only
  - Keep soft signals for nuance
  - Add hard rules for impossible cases (e.g., "person running" + standing_still_detected = exclude)
  - Hybrid approach for rare false positives
