# Semantic Frame Sampling vs. Fixed Intervals

Don't embed every frame or on a timer. Sample only when something changes.

---

## Context

**The problem:** Video is mostly redundant. A 1-hour video at 30 fps = 108,000 frames. Embedding every frame at 50ms per frame (CLIP inference) = 90 minutes per hour of video.

In a 3 TB archive (~1000 hours), naive embedding:
- 108 million frames to embed
- 1500+ hours of CLIP inference (even on GPU)
- Massive vector database bloat
- Wasted search latency (redundant vectors clutter results)

**The constraint:**
- 2-hour indexing budget for ~1000 hours of video
- Must keep inference time below 2-3 hours total

**What would break if we got it wrong:**
- Uniform sampling (every frame): Grossly exceeds time budget
- Too sparse sampling (every 30 seconds): Misses fast actions
- No temporal awareness: Embeds stable scenes repeatedly

---

## Options Considered

### Option 1: Fixed Interval Sampling (Every 3-4 Seconds)

Sample one frame every 3-4 seconds regardless of content.

For 30 fps video: ~8-10 frames per minute = ~500-600 frames per hour.

**Pros:**
- Simple to implement (one line: `fps / interval`)
- Predictable frame count
- Consistent coverage

**Cons:**
- Misses fast actions (person picks up object in 1-2 seconds)
- Over-samples static content (10 minutes of talking head = 150+ redundant frames)
- No awareness of scene changes
- Arbitrary interval (why 3 seconds? why not 2 or 5?)

**Real example:** 10-second sequence—person walks into room, picks up coffee cup, starts drinking.
- Fixed 3s: Frames at t=0s (entering), t=3s (walking), t=6s (drinking), t=9s (drinking)
- Missing: The moment they pick up the cup (~t=2s)
- False precision: Two nearly identical frames (drinking at t=6s and t=9s)

**Status:** Rejected

---

### Option 2: Semantic Sampling (Change-Based)

Sample when visual content meaningfully changes. Multiple conditions trigger a sample:

1. **Scene boundary** — First frame of new shot (detected via histogram delta)
2. **Motion spike** — Movement exceeds 2× rolling average
3. **Visual novelty** — Color/brightness changes exceed 1.5× rolling 75th percentile
4. **Safety fallback** — 6 seconds since last sample (prevents gaps)

Combine conditions with OR: sample if ANY trigger fires.

**Pros:**
- Captures action transitions naturally
- Respects video structure (scenes)
- Reduces redundant frames
- Adapts to content (fast motion → denser sampling; static → sparser)
- Fallback prevents gaps

**Cons:**
- More complex implementation (multiple detectors)
- Thresholds are heuristic (2×, 1.5×, 75th percentile)
- Must tune for different video types (webcam vs. cinema)
- Histogram detection can be slow on large frames

**Status:** Chosen

---

## Decision

Use semantic frame sampling with four triggers:

```
Sample if ANY condition is true:
  1. Histogram delta > 1.5× rolling 75th percentile  (visual novelty)
  2. Frame diff > 2× rolling average                (motion spike)
  3. Scene boundary detected                        (shot change)
  4. 6 seconds since last sample                    (safety)
```

**Target:** ~500-700 frames per hour of video.

---

## Why This Decision Fits the Constraints

**Inference time budget:**
- With semantic sampling: ~600 frames/hour × 1000 hours = 600K frames
- At 50ms per frame: 600K × 0.05s = 8.3 hours (feasible with 4+ workers)
- With fixed 3s: 500 frames/hour × 50ms = 8+ hours (barely fits)
- With all frames: 108M × 50ms = 1500+ hours (impossible)

**Action detection:**
- Fixed intervals: Misses sub-interval actions (picking up objects in <3s)
- Semantic: Scene + motion triggers catch the action moment

**Redundancy:**
- Fixed: Embeds static content repeatedly (talking head, static camera)
- Semantic: One frame per shot change, naturally sparse in static content

**Robustness:**
- Motion spike + visual novelty: Catches different types of changes
- Fallback at 6s: Guarantees temporal coverage even in low-motion scenes
- Rolling averages: Adapt to each video's typical motion/change rate

---

## Tradeoffs

### What We Accept

- **Heuristic thresholds:** 2×, 1.5×, 6 seconds are educated guesses, not guaranteed
  - Different content types (webcam vs. cinema) may need tuning
  - Trade: One config vs. per-video tuning

- **Computation cost:** Detecting scenes + motion in every frame
  - FFmpeg histogram + frame diff for each frame
  - Trade: ~1-2 minutes extra per video (worth 80× fewer embeddings)

- **Unpredictable frame counts:** Two videos of same length may have different sample counts
  - Trade: Acceptable; we only care about total inference time, not uniformity

### What We Give Up

- **Guarantees:** Can't promise "exactly N frames per minute"
- **Determinism:** Content-dependent sampling means identical video+config produces variable results
- **Simplicity:** Fallback logic + multi-condition sampling is more code

---

## Failure Modes

**How this can break:**

1. **Scene detection too aggressive**
   - Detects noise/flicker as scene boundary
   - Result: Over-sampling (1000+ frames/hour)
   - Detection: Monitor frame count during indexing
   - Mitigation: Require histogram delta above percentile threshold, not just any delta

2. **Motion spike threshold too low**
   - Camera pan or lighting flicker triggers false samples
   - Result: Wasted embeddings
   - Detection: Threshold set at 2× average (requires significant motion relative to content)
   - Acceptable: Occasional false positives < missing actions

3. **Fallback (6-second rule) too aggressive**
   - Static 10-minute interview: 100 fallback frames
   - Result: Unnecessary embeddings
   - Trade: Better than missing something at t=5:59
   - Mitigation: Increase fallback to 10-15 seconds if interviews common

4. **Threshold doesn't generalize**
   - Webcam (high motion, frequent changes) vs. cinema (planned shots, slow pans)
   - Result: Some content over/under-sampled
   - Detection: Manual spot-check of frame counts per video
   - Evolution: Per-genre thresholds if needed

---

## Evolution Path

### Current
- Global thresholds: 2×, 1.5×, 75th percentile, 6-second fallback
- One config for all videos

### Next
- Per-video adaptation: Detect video type (webcam, screen recording, cinema), adjust thresholds
  - High motion → lower thresholds (keep more frames)
  - Low motion → higher thresholds (fewer redundant frames)

### Later
- ML-based sampling: Train lightweight model to predict "is this frame worth embedding?"
  - Learn from user interactions (which frames they click on)
  - Adapt without manual tuning

### Alternative (Deferred)
- Chunk-based sampling: Different strategies for different types of scenes
  - Talking heads: One frame per 30 seconds
  - Action sequences: One frame per 0.5 seconds
  - Requires scene classification (requires embedding...)
