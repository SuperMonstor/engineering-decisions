# Recall-First Ranking Philosophy

Missing a result is worse than returning false positives. Rank to maximize recall, then rely on user to filter.

---

## Context

**The problem:** Search ranking has two failure modes:

1. **False negative** — User searches, result exists, but they don't see it.
   - Cost: User gives up, thinks video is lost, doesn't trust search
   - Recovery time: 30+ minutes (manually browse)

2. **False positive** — User searches, irrelevant result appears.
   - Cost: User sees noise, skips past it in 2 seconds
   - Recovery time: Minimal (user continues scrolling)

**The asymmetry:** False negatives are far more costly than false positives.

**The constraint:** In a personal video archive, you can't achieve perfect precision. CLIP embeddings, attributes, and temporal signals are all approximate. You must choose a ranking strategy that accepts noise.

---

## Options Considered

### Option 1: Precision-First (High Threshold)

Rank aggressively. Only return results you're confident about. Miss borderline cases.

Confidence threshold: 0.75+

```
Query: "person holding cup"
Results returned: Only frames where CLIP score > 0.75 AND temporal persistence > 0.9 AND proximity confirmed
Noise: Very low
Recall: ~60% (miss many valid moments)
```

**Pros:**
- Clean results
- User doesn't see noise
- Search feels "reliable"

**Cons:**
- Miss valid results
- False negatives are worse cost than false positives
- User loses trust if they can't find things they know exist
- Sets unrealistic expectations (can't maintain 100% precision)

**Status:** Rejected

---

### Option 2: Recall-First (Low Threshold)

Rank inclusively. Return everything that *might* match. Rely on ranking to show best first.

Confidence threshold: 0.35+

```
Query: "person holding cup"
Results returned: All frames with reasonable CLIP similarity + any attribute match, ranked by confidence
Noise: Higher
Recall: ~95%
```

**Pros:**
- High recall (catch most relevant results)
- User finds what they're looking for
- False positives ranked low (user scrolls past easily)
- Honest about uncertainty (results ranked by confidence, not binary yes/no)

**Cons:**
- Noise in results
- User scrolls past false positives
- Might feel "inefficient"

**Status:** Chosen

---

## Decision

**Maximize recall. Rank results by confidence, and let users filter.**

**Ranking strategy:**

```
confidence = clip_similarity × attribute_match_score × temporal_signal_score

Sort all results by confidence (descending)
Return top 50-100 per page
Do not hard-filter based on confidence threshold
```

**Confidence range:** 0.3 to 1.0
- 0.9+: High confidence (CLIP + attributes + temporal signals all agree)
- 0.7-0.9: Medium confidence (mostly signals align)
- 0.5-0.7: Lower confidence (some signals present, some missing)
- 0.3-0.5: Borderline (CLIP match only, or weak attribute/temporal signal)

All returned. None excluded.

**User controls precision:**
- First page: High-confidence results (most relevant)
- Later pages: Lower-confidence, more exploratory results
- User can stop scrolling when results become too noisy

---

## Why This Fits the Constraints

**Cost asymmetry:** False negatives far worse than false positives.
- Missing a result costs user 30+ minutes (manual search)
- False positive costs user 2 seconds (skip to next)
- Recall-first optimizes for the expensive failure mode

**Personal archive context:**
- User knows what they're looking for (has specific memory in mind)
- User can quickly judge if result is relevant
- User benefits from exploratory results (discovers unexpected clips)

**Ranking transparency:**
- Confidence score tells user why result is ranked where
- Low-confidence results not hidden; just ranked lower
- User can decide: "This seems unlikely but let me check anyway"

**Graceful degradation:**
- Errors in signals don't break recall
- Wrong attribute? Still ranked high if CLIP is good
- Missing temporal signal? Still ranked if CLIP + attributes align

---

## Tradeoffs

### What We Accept

- **Noise in results** — False positives appear, even in top results
  - Trade: Recall > precision
  - Mitigated: Confidence ranking puts best-matching first

- **Uncertainty communicated to user** — Results ranked by confidence, not binary
  - Trade: Clarity vs. uncertainty
  - Acceptable: Personal archive is exploratory; users understand uncertainty

- **Slower iteration** — User scrolls past false positives before finding relevant result
  - Trade: Miss < noise
  - Acceptable: Scrolling fast; missing is worse

- **Storage/compute cost** — Rank more results (slower search)
  - Trade: Latency vs. recall
  - Acceptable: Can optimize ranking with caching

### What We Give Up

- **Perfect precision** — Can't guarantee "every result is relevant"
- **Binary yes/no** — Can't say "definitely matches" or "definitely not"
- **Efficiency** — User might scroll more to find results

---

## Failure Modes

**How this can break:**

1. **Ranking is broken (bad confidence formula)**
   - False positives ranked above true positives
   - Result: User sees noise before relevant results
   - Detection: User scrolls past top results, finds it later
   - Mitigation: Review confidence formula; validate on manual test set

2. **Confidence threshold is too low**
   - 0.3 threshold includes random noise
   - Result: User sees dozens of irrelevant results first
   - Detection: User reports "too much noise"
   - Mitigation: Raise threshold to 0.4 or 0.5; tune based on feedback

3. **Confidence scores don't match user intuition**
   - CLIP says 0.8, user says "this isn't relevant"
   - Result: User loses trust in ranking
   - Detection: Spot-check low-precision results
   - Mitigation: Adjust signal weights; improve underlying signals

4. **Search becomes slow with low thresholds**
   - More results returned = more computation
   - Latency increases
   - Detection: Monitor query latency
   - Mitigation: Pagination (return top 100, load more on scroll)

---

## Evolution Path

### Current
- Global confidence threshold (0.35+)
- All results above threshold ranked equally, sorted by score
- Confidence is product of three factors (CLIP × attribute × temporal)

### Near Term
- Per-query thresholds
  - Action queries might need higher threshold (temporal signals required)
  - Attribute queries lower threshold (less noise from attributes alone)
  - Adaptive thresholds based on query complexity

- Confidence calibration
  - Validate that confidence scores reflect actual relevance
  - Adjust signal weights based on user feedback (clicks, skips)

### Later
- Learn confidence formula from user interactions
  - Track which results users click on
  - Which results users skip
  - Adjust weights to maximize click-through rate

- User-controlled precision slider
  - "Show me everything (0.3+)" to "Show me only high-confidence results (0.8+)"
  - Lets user trade recall for precision based on their preference

### Alternative (Deferred)
- Separate ranking buckets by confidence range
  - Show high-confidence results (0.8+) first
  - Only show medium-confidence (0.5-0.8) if user scrolls
  - Hide low-confidence (0.3-0.5) by default
  - User can opt-in to see all
