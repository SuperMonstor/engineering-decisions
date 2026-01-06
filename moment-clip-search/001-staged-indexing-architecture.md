# Staged Indexing Architecture

Index billions of frames without waiting 2-3 days or overloading memory.

---

## Context

**The problem:** Naive approach indexes a video file sequentially: scan → sample frames → generate embeddings → store vectors. Single-threaded, synchronous, start-to-finish.

For a 3-4 TB personal archive:
- CLIP inference is the bottleneck (GPU or CPU)
- Memory grows unbounded with frame buffers
- User must wait days before search works
- Any failure requires restart from frame 0

**The constraint:** Users need search working in ~2 hours, not 2-3 days. They should be able to start searching while indexing continues in the background.

**What would break if we got it wrong:**
- Full sequential pipeline = users abandon the tool
- Buffering all frames in memory = crashes on large files
- Blocking UI during indexing = unusable
- No recovery = restart entire process on failure

---

## Options Considered

### Option 1: Sequential Everything (Initial LLM Suggestion)

Process each video completely before moving to the next:
- Scan → sample → embed → store → done
- Simple implementation
- Easy to reason about

**Pros:**
- Straightforward state machine
- No cross-process coordination
- Easy debugging

**Cons:**
- 2-3 days per video is unusable
- Memory bloat from buffering frames
- Entire process blocked on slowest step (CLIP inference)
- User waits days before first search

**Status:** Rejected

---

### Option 2: Staged Pipeline with Decoupling

Split indexing into discrete, sequential stages. Each stage processes all frames before next stage runs:

```
Stage 1: Scan & Metadata     (fast, synchronous)
Stage 2: Scene Detection     (medium, can batch)
Stage 3: Semantic Sampling   (medium, I/O bound)
Stage 4: CLIP Embedding      (slow, parallelizable)
Stage 5: Storage             (fast, bulk insert)
```

Each stage:
- Reads from previous stage's output
- Writes to temp storage (SQLite + disk frames)
- Can be parallelized independently
- Fails gracefully (restart from that stage)

**Pros:**
- Fast stages unblock each other
- CLIP can run multi-process/GPU without memory bloat
- User can search after stage 2-3 (before all embedding done)
- Checkpoint recovery (restart failed stage, not full pipeline)
- Natural parallelization points

**Cons:**
- Requires intermediate storage (disk I/O)
- More complex state management
- Need to design what "complete enough to search" means

**Status:** Chosen

---

## Decision

Split indexing into 5 stages. Each stage must complete before the next begins. User can initiate search after stage 3 (semantic sampling complete), with results improving as stages 4-5 finish in background.

### Stage Responsibilities

| Stage | Input | Output | Duration | Can Parallelize |
|-------|-------|--------|----------|-----------------|
| **1. Scan** | Video file path | Video metadata (duration, size) | Seconds | Per video |
| **2. Scene Detection** | Video file | Scene boundaries (histogram deltas) | Minutes | Per video |
| **3. Semantic Sampling** | Video file + scenes | Sampled frame timestamps | Minutes | Per video |
| **4. Embedding** | Video file + timestamps | CLIP vectors (512D) | **Hours** | Multi-process + GPU |
| **5. Storage** | Vectors + metadata | Qdrant + SQLite | Minutes | Batch insertion |

### Why This Fits the Constraints

**2-hour indexing target:**
- Stages 1-3: ~20-30 min (I/O bound, parallelizable across videos)
- Stage 4: ~80-90 min (CLIP inference, 4+ worker processes, optional GPU)
- Stage 5: ~5-10 min (batch insert)

Total: ~2 hours for typical archive.

**Searchability before completion:**
- After stage 3: ~500-700 frames per video sampled
- After stage 4: Full CLIP embeddings available
- After stage 5: Data persisted

User can search after stage 3, but results improve quality as stage 4 completes.

**Memory safety:**
- Each stage reads/writes bounded chunks
- Frames held in memory only during active processing
- No accumulation across stages

**Recovery:**
- Failed stage 4 (embedding)? Restart stage 4 for that video
- Don't re-run stages 1-3
- Partially complete videos are usable (partial embeddings)

---

## Tradeoffs

### What We Accept

- **Disk I/O cost:** Intermediate frames written to disk (scene detection output)
  - Necessary for memory safety on multi-hour videos
  - Trade: Disk space ~50GB per TB of video for extracted frames (temporary, cleaned after embedding)

- **Complexity:** State management across 5 stages
  - Trade: Worth it for 2-hour indexing vs. 2-3 day wait
  - Mitigated: Each stage is independent; failures don't cascade

- **Partial search results during indexing:**
  - Stage 3 → stage 4 gap means some frames not yet embedded
  - User must understand: Results improve as indexing completes
  - Acceptable: Better than no search for hours

### What We Give Up

- **Single-shot simplicity:** Can't do "index then search"
- **Streaming results:** Must wait for stage 3 before any results
- **Transactional guarantees:** Stages are not atomic; partial failure leaves intermediate state

---

## Failure Modes

**How this can break:**

1. **Stage 4 worker crash during embedding**
   - Some frames embedded, some not
   - Detection: Track cursor per video in SQLite (stage_4_completed_up_to_frame)
   - Action: Restart stage 4 from that cursor

2. **Disk fills during frame extraction (stage 3)**
   - Extracted frames use ~15% of video file size
   - Detection: Check disk before stage 3 starts
   - Action: Fail fast with clear message; user cleans disk, restarts

3. **Qdrant connection lost during storage (stage 5)**
   - Vectors generated but not persisted
   - Detection: Qdrant unavailable error
   - Action: Hold vectors in temp file; retry stage 5

---

## Evolution Path

### Early (Current)
- Stages run sequentially for single video
- No parallelization across videos
- User indexes one at a time

### Medium Term
- Queue multiple videos; stages run in parallel
  - Video A in stage 4 while Video B in stage 2
  - Requires queue management + resource limits

### Later
- Continuous indexing: New videos added to queue; existing search uninterrupted
- Incremental re-indexing: Update only changed videos
- Deduplication: Skip frames that already exist in database
