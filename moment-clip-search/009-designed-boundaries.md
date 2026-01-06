# Designed Boundaries: What This System Does Not Do

Explicitly document what the system is not designed for. These are intentional boundaries, not limitations to be fixed.

---

## Context

**The problem:** Every system has limits. The question is whether limits are:

1. **Accidental constraints** — "We didn't implement this yet" (fixable)
2. **Technical limitations** — "Current technology can't do this at scale" (maybe fixable with more work)
3. **Designed boundaries** — "We chose not to support this" (intentional trade-off)

Documenting designed boundaries is important because:
- Users know what to expect
- They don't report missing features as bugs
- You don't waste time trying to fix fundamental limitations

**The constraint:** This system is optimized for *sustained actions* and *attributes*. Not everything else.

---

## What Works Well

These are design strengths, intentionally optimized for:

| Category | Works | Example |
|----------|-------|---------|
| **Static attributes** | ✓ | "Blonde woman", "person with glasses" |
| **Object co-presence** | ✓ | "Person with cup", "man at laptop" |
| **Sustained actions** | ✓ | "Holding", "carrying", "walking" (>1-2s) |
| **Expression/state changes** | ✓ | Expression changes that persist across frames |
| **Spatial relationships** | ✓ | "Person near window", "person at table" |

---

## Designed Boundaries

These are intentionally not supported:

### 1. Sub-Second Micro-Events

**Not supported:** Single-frame or sub-second actions

Examples:
- "Person blinking" (milliseconds)
- "Person throwing" if throw lasts <500ms
- "Flash of light"
- "Micro-expression" (psychologically distinct emotions)

**Why:**
- Sampling strategy targets 500-700 frames/hour (1-2 frames per second)
- Miss sub-second events naturally
- Temporal verification requires 6+ frame burst (requires 2+ seconds of video)

**Cost of supporting:**
- Increase frame sampling 100×: 500→50,000 frames/hour
- Increase CLIP inference time 100×: 8 hours → 800 hours
- Prohibitive

**Decision:** Not worth it for personal archive (user usually remembers ~second-level granularity)

---

### 2. Single-Frame Moments

**Not supported:** Events that happen in one frame only

Examples:
- "Someone pointing" (single point)
- "Person raising hand" (if just one frame)
- "Object disappearing" (frame-to-frame vanishing)

**Why:**
- Temporal verification requires persistence across multiple frames
- Single-frame events have zero persistence signal
- CLIP alone can't verify temporal coherence

**Cost of supporting:**
- Remove temporal verification (increases false positives for actions)
- Rely only on CLIP (returns noise)

**Decision:** Single-frame moments are usually errors (blur, freeze frame, artifact). Not intentional actions.

---

### 3. Mental States & Intent

**Not supported:** Inferring internal states or intent

Examples:
- "Person thinking" (no behavioral signal)
- "Person feeling happy" vs. "performing happy expression"
- "Person hesitating" (psychological state, no clear action)
- "Person deliberating" (internal cognition)

**Why:**
- These require understanding intent, not behavior
- CLIP + attributes can detect behavior (smile, pause)
- Can't infer why (happy vs. acting happy vs. nervous)
- Would require psychological model, not computer vision

**Cost of supporting:**
- Multimodal reasoning (audio, text, body language)
- Adversarially difficult (humans disagree on intent)
- Unreliable (high false positive rate)

**Decision:** This is a fundamentally different problem than search. Not in scope.

---

### 4. Fine Social Interpretation

**Not supported:** Nuanced social understanding

Examples:
- "Person flirting" (requires understanding of subtle social cues)
- "Person being sarcastic" (requires tone, language understanding)
- "Person agreeing with someone" (requires social context)
- "Person dominating conversation" (social hierarchy)

**Why:**
- Requires understanding conversational context
- Relies on audio, language, social dynamics
- Ambiguous even for humans
- Requires multi-frame context + semantics

**Cost of supporting:**
- Audio processing + language understanding
- Contextual reasoning across long time spans
- Still unreliable (high disagreement on interpretation)

**Decision:** Explicitly out of scope. Not a video search problem; a social AI problem.

---

### 5. Symbolic & Abstract Actions

**Not supported:** Actions that are primarily symbolic

Examples:
- "Person agreeing" (nodding is agreement, but not always)
- "Person refusing" (shaking head)
- "Person voting" (procedural, not behavioral)
- "Person celebrating" (cultural, context-dependent)

**Why:**
- Same behavior means different things in different contexts
- Requires cultural / contextual understanding
- Ambiguous interpretation (nod = agreement, but could also be "I acknowledge I heard you")

**Cost of supporting:**
- Context reasoning
- Semantic understanding
- Still unreliable

**Decision:** These are better served by metadata/tags than video search.

---

### 6. Adversarial / Occluded Scenarios

**Not supported:** Actions where key actors are hidden or obscured

Examples:
- "Person under blanket" (person action, face/pose hidden)
- "Person in dark room" (action visible only by silhouette)
- "Person partially behind door" (half-occluded)
- "Person in vehicle" (body language reduced)

**Why:**
- Face detection fails (face obscured)
- Attribute detection fails (body pose reduced)
- CLIP struggles with partial/low-quality input
- Temporal signals degraded (can't see motion clearly)

**Cost of supporting:**
- More sophisticated pose estimation
- 3D reasoning (infer hidden body parts)
- Lower-light video handling
- Diminishing returns for personal archive

**Decision:** Not in scope. Support well-lit, mostly-visible scenarios.

---

## Designing the Boundary

**How we made these decisions:**

1. **Optimization target:** Sustained, visible, behavioral actions (>1 second, mostly visible, clear motion)
2. **Trade-off:** Everything else we don't support (to stay within 2-hour indexing budget, <5s search latency)
3. **Future:** If constraints change (more time, more compute), some boundaries might shift

**Honest assessment:**
- Current design is NOT good at sub-second events, single frames, mental states, or social interpretation
- It IS good at: "Find me that moment where X happened" (X = visible, sustained, clear action)

---

## Why Document Boundaries?

1. **Manage expectations** — Users know what to expect
2. **Prevent wasted effort** — Don't try to "fix" designed boundaries
3. **Justify trade-offs** — Explain why we optimized for sustained actions over other use cases
4. **Evolve intentionally** — When boundaries do shift, it's a deliberate decision, not drift

---

## Evolution Path

**If constraints change, these boundaries might shift:**

### If More Compute Available
- GPU acceleration reduces CLIP inference time 10×
- Could increase frame sampling to 5000-7000 frames/hour (approach sub-second events)
- Would support faster actions

### If Multimodal Input Available
- Audio + transcript could support intent detection
- Could infer "Person celebrating" from audio tone + motion
- Out of scope for now (video-only)

### If User Feedback Demands It
- If many searches fail due to designed boundary
- May reconsider (e.g., support more single-frame events)
- Would require tradeoff analysis (what gets deprioritized?)

### Deferred Boundaries
These might eventually be supported, but not in current design:

| Boundary | Path | Effort |
|----------|------|--------|
| Sub-1-second events | Denser sampling + temporal reasoning | High |
| Single-frame moments | Remove temporal verification | Medium (but increases false positives) |
| Intent detection | Multimodal + context reasoning | Very high |
| Occluded scenarios | Pose estimation + 3D reasoning | High |

---

## What This Means for Users

**Tell users explicitly:**

✓ **Good for:**
- "Find me the moment where I was holding a cup"
- "Show me times person was sitting at the table"
- "Where was the person wearing glasses?"
- "Find moments with two people together"

✗ **Not good for:**
- "Show me every time person blinked"
- "Find when person looked away" (single moments)
- "When was person thinking?" (internal state)
- "Show me the best part" (requires taste judgment)

This is intentional design, not a limitation to apologize for.
