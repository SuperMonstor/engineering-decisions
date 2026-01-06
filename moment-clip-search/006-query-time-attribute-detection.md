# Query-Time Attribute Detection

Detect face attributes (gender, age, hair color) during search, not during indexing.

---

## Context

**The problem:** Users search with attributes: "blonde woman", "young man", "person with gray hair."

Attributes require detection models:
- Face detection
- Gender classification
- Age bucketing (young / middle / old)
- Hair color detection

**Two possible architectures:**

1. **Index-time:** Run attribute detection on every sampled frame during indexing. Store results in SQLite.
2. **Query-time:** Run attribute detection only on candidate frames during Phase 1 search.

**The constraint:** Indexing has a ~2-hour budget. Attribute detection is expensive (adds 500-1000ms per frame for face detection + classifiers).

**What would break if we got it wrong:**
- Index-time only: Exceed 2-hour indexing budget
- Query-time only: Searches are slower
- No attributes: Can't search by gender/age/appearance

---

## Options Considered

### Option 1: Index-Time Attributes

Run face detection + classifiers on all sampled frames during indexing. Store in SQLite.

**Indexing:**
```
For each sampled frame:
  1. CLIP embedding (50ms)
  2. Face detection (300-500ms)
  3. Gender classification (50ms)
  4. Age bucketing (50ms)
  5. Hair color (50ms)
  Total per frame: 500-700ms
```

For 600 frames/hour × 1000 hours = 600K frames:
- At 600ms per frame: 600K × 0.6s = 360,000 seconds = **100+ hours of attribute detection**
- Plus CLIP: 8+ hours
- **Total: 110+ hours indexing (impossible)**

**Pros:**
- Search is fast (attributes pre-computed)
- No latency during search

**Cons:**
- Exceeds 2-hour indexing budget by 50×
- Attribute detection runs on frames where face isn't relevant
- Some frames have low-quality faces (side profile, obscured)
- Static cost for all searches, even those not using attributes

**Status:** Rejected

---

### Option 2: Query-Time Attributes

Run attribute detection only on candidate frames during Phase 1 search.

**Search process:**
```
For each batch of candidate frames:
  1. CLIP search (O(log N) in Qdrant)
  2. Get top 200 scenes
  3. For each scene's entry frame:
     - Face detection (300-500ms)
     - Gender, age, hair detection (150ms)
  4. Apply attribute filtering + soft-ranking
```

For typical search:
- CLIP search: 1-2s
- Attribute detection: ~100ms per frame × 50-100 candidates = 5-10s
- **Total: 6-12s**

**Pros:**
- Indexing stays fast (2 hours)
- Only detect attributes for candidate frames (not all frames)
- Can skip attribute detection for non-attribute queries
- Selective: Only high-scoring frames from Phase 1 get checked

**Cons:**
- Search latency increases 5-10s for attribute-heavy queries
- Attribute models must run at query time
- Cold-start: First search slower (model loading)

**Status:** Chosen

---

## Decision

**Detect attributes at query time, not indexing time.**

**Algorithm:**

During Phase 1 search:
```
1. CLIP search returns top 200 scenes (ranked by embedding similarity)
2. Collapse to unique videos (one best scene per video)
3. For each video's entry scene:
   a. Load frame from disk (cached)
   b. Run face detection
   c. If face found:
      - Gender classification
      - Age bucketing
      - Hair color detection
   d. Store attributes in session state
4. Apply attribute filtering:
   - Query: "blonde woman"
   - Filter: (gender == "female") AND (hair == "blonde")
   - Score: clip_similarity × (1.2 if matches, 0.8 if missing, 1.0 if unknown)
5. Sort/re-rank by combined score
```

**Attribute handling:**
- Low confidence → Store as "unknown" (not false)
- Unknown attributes: Don't filter, don't boost
- Soft scoring: Matches boost 1.2×, mismatches reduce 0.8×

---

## Why This Fits the Constraints

**2-hour indexing budget:**
- No attribute detection during indexing
- CLIP only: 600K frames × 50ms = 8+ hours (with workers)
- Attributes deferred to search time

**Selective detection:**
- Attribute models run on ~100-200 candidates per search (top-ranked frames)
- Not on all 600K frames
- Only on frames that already passed CLIP ranking

**Cost-benefit:**
- Attribute queries are 10-20% of searches (estimate)
- Attribute detection adds 5-10s, but only for those queries
- Static queries (70% of searches) unaffected

**Quality improvement:**
- Only detect on high-CLIP-score frames (less noise)
- Can skip low-scoring candidates (don't waste detection on unlikely frames)
- Attribute detection only on frames where it matters

---

## Tradeoffs

### What We Accept

- **Slower attribute queries** — "Blonde woman" takes 10-15s instead of 2s
  - Trade: Query latency vs. indexing speed
  - Acceptable: Users expect attribute searches to be slower

- **Face detection failures** — Some frames don't have detectable faces
  - Result: Attribute = "unknown" (doesn't filter, just doesn't boost)
  - Acceptable: Soft scoring handles missing attributes gracefully

- **Repeated detection per search** — Each search re-detects same faces
  - Trade: Computation vs. storage
  - Acceptable: Detection is fast enough; cache frames in memory

- **Cold-start latency** — First search loads face detection model (~1s)
  - Trade: One-time latency vs. lower indexing cost
  - Acceptable: Model loaded once per backend instance

### What We Give Up

- **Pre-computed attributes** — Can't index once and serve instantly
- **Guaranteed attribute coverage** — Can't promise all frames have attributes
- **Indexed attribute search** — Can't use Qdrant vectors for attribute queries (must run detection)

---

## Failure Modes

**How this can break:**

1. **Face detection is unreliable**
   - Profile faces, obscured faces, far-away faces not detected
   - Result: High false negatives (user searches "blonde woman", misses relevant clips)
   - Detection: User reports "I know this person is in the video but they didn't show up"
   - Mitigation: Fallback to manual face detection (user marks faces); hybrid mode

2. **Attribute detection is inaccurate**
   - Gender classifier trained on biased data
   - Age bucketing has high error rate
   - Hair color confused with lighting
   - Result: Wrong attributes reduce ranking
   - Detection: Spot-check detection results manually
   - Mitigation: Lower confidence threshold; use attribute as weak signal, not hard filter

3. **Attribute search becomes slow**
   - Face detection + classifiers take >15s per batch
   - User abandons search
   - Detection: Monitor Phase 1 latency for attribute queries
   - Mitigation: Parallelize detection; skip low-scoring candidates

4. **Memory bloat from cached frames**
   - Loading 200 frames into memory for detection
   - Out of memory on resource-constrained hardware
   - Detection: Monitor memory usage during search
   - Mitigation: Stream-process frames; don't cache all at once

5. **Model inconsistency**
   - Different runs give different attribute predictions
   - User confused by inconsistent results
   - Detection: Deterministic outputs (set random seed)
   - Mitigation: Cache attribute predictions per frame; don't re-detect

---

## Evolution Path

### Current
- Run detection on candidate frames only
- Soft scoring (matches boost, mismatches reduce)
- No caching between searches

### Near Term
- Cache detected attributes per frame ID
  - Store (frame_id, face_detected, gender, age, hair) in SQLite
  - Avoid re-detecting same frame
  - Index for fast lookup during search

- Parallel detection
  - Detect multiple frames concurrently
  - Reduce latency from serial processing

### Later
- User-provided face anchors (manual marking)
  - User marks "this is me" in one frame
  - Use as reference for finding similar faces
  - Hybrid: Detection + embedding-based face recognition

- ML-based attribute search
  - Train embeddings for attributes (gender, age, hair)
  - Use vector search instead of heuristic detection
  - Avoid running classifiers at query time

### Alternative (Deferred)
- Indexing with GPU acceleration
  - If GPU available, detect attributes during indexing (cheap)
  - GPU makes attribute detection 10× faster
  - Trade: Requires GPU; adds cost
