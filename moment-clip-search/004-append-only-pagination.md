# Append-Only Pagination Invariant

Once a result is shown to the user, never move it. Only append new results to the tail.

---

## Context

**The problem:** As the user scrolls, Phase 2 verification completes, adding new data. Results that scored 0.65 after Phase 1 might score 0.45 after verification. Should they move down in the list?

**Naive approach:** Dynamically reorder results. Top 10 changes as verification completes.

Example:
```
Initial (Phase 1 only):
1. [0.85] Person holding cup (entryScene: 00:05)
2. [0.80] Person with cup nearby (entryScene: 00:12)
3. [0.75] Person in kitchen (entryScene: 00:03)

After Phase 2:
1. [0.92] Person with cup nearby (confirmed holding) ← Jumped from #2 to #1
2. [0.85] Person holding cup (barely holding) ← Dropped from #1 to #2
3. [0.75] Person in kitchen (still in kitchen) ← Same
```

User saw result #1, scrolled, comes back, and #1 is now a different video. **User is confused.**

**The constraint:** Users build a mental model of results as they scroll. Reordering after exposure breaks trust and prediction.

---

## Options Considered

### Option 1: Dynamic Reordering

Re-rank results in real-time as Phase 2 verification completes.

- Results always reflect latest confidence scores
- Most accurate ranking

**Pros:**
- Highest quality results (respects verification)
- No stale data

**Cons:**
- User's mental model breaks (result they saw moves)
- Duplicates possible (re-fetch same video if reordered back into view)
- Pagination becomes unreliable (jump to page 3, scroll, come back, page layout changed)
- User loses trust ("why did my result disappear?")
- Complex implementation (track which results shown, re-rank only hidden ones)

**Status:** Rejected

---

### Option 2: Frozen Snapshots

Snapshot results once, never change them.

- Show initial Phase 1 results
- Don't run Phase 2 (too slow)

**Pros:**
- Simple, predictable

**Cons:**
- No verification for action queries
- Returns lots of noise
- User doesn't get benefit of Phase 2 refinement

**Status:** Rejected

---

### Option 3: Append-Only with Frozen Results

Once a result is exposed (shown to user), it's frozen. Never reorder. New results append to the tail.

**Invariant:** "Once exposed, forever frozen."

```
User sees page 1:
1. [0.85] Person holding cup (entryScene: 00:05)
2. [0.80] Person with cup nearby (entryScene: 00:12)
3. [0.75] Person in kitchen (entryScene: 00:03)

Phase 2 verification completes. Person #2 is actually holding (0.92), Person #1 is barely holding (0.45).
Do we reorder? NO. Frozen.

User scrolls to page 2. New results fetch from Qdrant, skip already-frozen videos:
4. [0.70] Someone eating (entryScene: 01:45)
5. [0.68] Person at table (entryScene: 02:10)
```

Frozen results stay in place. New results append to tail. No reordering.

**Pros:**
- User mental model stays consistent
- No duplicates (frozen set tracks shown videos)
- Stable pagination (results don't move)
- Phase 2 still provides value (ranks new batch of results)
- Implementation tractable (append only, no reordering)

**Cons:**
- Early results might not be globally optimal (highest-scoring result might be page 4)
- User sees suboptimal ranking initially
- No way to "re-sort" results
- Verification doesn't improve already-shown results

**Status:** Chosen

---

## Decision

Implement append-only pagination:

**Session state:**
```typescript
frozenResults: Video[]       // Already shown to user
frozenVideoIds: Set<string>  // O(1) lookup to avoid duplicates
qdrantOffset: number         // Resume point in vector search
qdrantExhausted: boolean     // All results consumed
```

**Algorithm:**
1. User scrolls to next page
2. Check if enough frozen results cached to fill next page
3. If yes: Slice from `frozenResults` (instant)
4. If no: Resume Qdrant search from `qdrantOffset`
   - Fetch next 200 scenes
   - Skip any scenes for already-frozen videos
   - Collapse scenes → videos (one best scene per video)
   - Run Phase 2 if needed
   - Append new videos to `frozenResults`
   - Return next page

**Guarantees:**
- Frozen videos never reorder
- No duplicate videos across pages
- Video appears at most once (tracked in `frozenVideoIds`)
- Later pages have lower-scoring results (by design)

---

## Why This Fits the Constraints

**User mental model:**
- Results are stable
- Scrolling doesn't change what they saw before
- Predictable: Later pages have lower confidence than earlier pages

**No duplicates:**
- Frozen set prevents showing same video twice

**Natural ranking:**
- Qdrant returns scenes in descending score order
- Batch 1 (offset 0-200): Scores 0.95 → 0.70
- Batch 2 (offset 200-400): Scores 0.70 → 0.50
- Batching respects global ordering naturally (no hand-crafted reordering needed)

**Implementation simplicity:**
- Append only (no reordering logic)
- O(1) duplicate check (set lookup)
- Stateless resumption (offset + exhausted flag)

---

## Tradeoffs

### What We Accept

- **Early results might not be globally optimal** — Video with highest final score might be on page 4
  - Trade: Consistent UX > perfect ranking
  - Acceptable because: Qdrant ordering is pretty good; manual re-sorting is rare user need

- **Phase 2 doesn't improve shown results** — Already-frozen results stay at Phase 1 score
  - Trade: Frozen consistency > dynamic re-ranking
  - Mitigated: Phase 2 still improves results for next page

- **No manual sorting** — User can't re-sort by date, relevance, etc.
  - Trade: Simpler implementation
  - Acceptable: Search is primary use case; browsing by attribute is secondary

### What We Give Up

- **Global optimization** — Can't guarantee global top-N results
- **Dynamic refinement** — Can't update old results with new data
- **Flexibility** — User can't say "show me in different order"

---

## Failure Modes

**How this can break:**

1. **Early batches have many false positives**
   - Phase 1 is noisy, Phase 2 would filter them
   - But they're frozen before verification
   - Detection: User reports first page is worse than later pages
   - Mitigation: Run Phase 2 on entry scenes before appending to frozen (adds 5-10s latency)

2. **Frozen set gets out of sync**
   - Bug: Frozen video somehow re-appears in new results
   - Result: Duplicate video across pages
   - Detection: Unit tests on deduplication logic
   - Recovery: Clear frozen set if corruption detected

3. **Qdrant offset lost on error**
   - User searching, crash mid-pagination
   - Result: Lost resume point; must start from offset 0
   - Detection: Session state persisted to DB
   - Mitigation: Replay detection; if offset < last page returned, resume from last page

4. **User expectations mismatch**
   - Expects "top 10 best results" but gets page-dependent ranking
   - Complains results aren't sorted
   - Detection: User feedback
   - Evolution: Add sorting option (re-fetch, apply new sort)

---

## Evolution Path

### Current
- Single sort order (append-only, descending by initial confidence)
- Frozen from first exposure

### Near Term
- Verify entry scenes before appending (run Phase 2 on first batch before showing)
- Reduces noise in early results

### Later
- Add explicit "re-sort" action (user can request re-ranking by different criteria)
  - Requires re-running search with different parameters
  - Clears frozen set; starts fresh

### Alternative (Deferred)
- Time-decay: Older results gradually drop in ranking as new results come in
  - Complex; violates append-only principle
  - Probably not worth it
