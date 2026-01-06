# LLM Query Parser: Lightweight Local Semantic Normalizer

Use a lightweight local LLM (Qwen 2.5 1.5B via Ollama) as query parser, not regex-only or cloud-based.

---

## Context

**The problem:** Users write natural language queries, not parser-friendly syntax.

Examples:
- "guy awkwardly holding a mic"
- "kid about to jump into water"
- "older woman reacting to bad news"
- "someone nervously pacing"

Regex-based parsing cannot keep up without exploding in complexity. It misses synonyms, context-dependent phrasing, and semantic subtlety.

**The constraint:** Query parsing runs on every search. Must be:
- Sub-100ms latency (interactive UI)
- Deterministic (same query = same parse)
- Offline-capable (desktop app, no cloud dependency)
- Privacy-preserving (no external API calls)

**What would break if we got it wrong:**
- Cloud LLM: Network dependency in hot path, cost per query, privacy violation
- Regex-only: Missing semantic variations, low recall (user can't find results)
- Heavy local model: Too slow (>500ms per query), memory bloat, fragile

---

## Options Considered

### Option 1: Regex-Only Parser

Hand-written rules for gender, age, verbs, attributes.

```
if "blonde" in query: gender_hint = "female", hair = "blonde"
if "old" or "elderly" in query: age_bucket = "old"
if "holding" in query: action_verb = "hold"
```

**Pros:**
- Deterministic
- Fast (milliseconds)
- No model dependency
- Offline

**Cons:**
- Cannot keep up with natural language variation
- Low recall (miss "guy with cup" if not in rules)
- Explodes in complexity (exception for every exception)
- Breaks on synonyms ("blonde" ≠ "platinum", "elderly" ≠ "aged")

**Status:** Rejected (insufficient recall for creative language)

---

### Option 2: Cloud-Based LLM (OpenAI, Anthropic)

Send queries to external API for semantic parsing.

**Pros:**
- Best-in-class model quality
- Easy to implement
- State-of-the-art accuracy

**Cons:**
- Network dependency in hot path (every search)
- Per-token cost (adds up with 1000s of queries)
- Privacy violation (queries sent to cloud)
- Unacceptable for offline-first desktop app
- Vendor lock-in

**Status:** Rejected (violates offline and privacy constraints)

---

### Option 3: Heavy Local Model (Llama 2 7B, Mistral 7B)

Large model running locally via Ollama.

**Pros:**
- Good model quality
- Offline-capable
- Privacy-preserving

**Cons:**
- 500ms–1s latency per query (unacceptable for interactive UI)
- 8GB+ RAM required (too much for user hardware)
- Brittle inference (model crashes under concurrent load)

**Status:** Rejected (latency and hardware requirements too high)

---

### Option 4: Lightweight Local LLM (Qwen 2.5 1.5B via Ollama)

Small semantic normalizer running locally.

**Pros:**
- 50–100ms latency on Apple Silicon (acceptable for UI)
- <2GB memory footprint
- Offline-capable
- Privacy-preserving
- No per-token cost
- Better instruction-following than Phi-3 Mini
- Smaller hallucination rate than larger chat models

**Cons:**
- Lower absolute model quality than larger models
- JSON output not guaranteed
- Requires guardrails around confidence and validation
- Negation handling is brittle

**Status:** Chosen

---

## Decision

Use Qwen 2.5 1.5B via Ollama as query parser semantic normalizer.

**Architecture:**

```
User Query
    ↓
Two-Tier Parser:
    1. Fast heuristic pass (regex):
       - Obvious gender words ("man", "woman", "guy")
       - Explicit age terms ("young", "old", "elderly")
       - Simple verbs ("holding", "walking", "running")
    2. If heuristic confidence < threshold OR query length > N tokens:
       - Send to Qwen 2.5 1.5B
       - Request JSON output: {gender, age, hair, action_verb, context, confidence}
    ↓
Parsed Query with Confidence Scores
    ↓
Phase 1 Search (CLIP + attributes + soft signals)
```

**Model choice rationale:**
- Qwen 2.5 1.5B: Best tradeoff of latency (50–100ms), accuracy, and memory
- Ollama: Local inference framework, no setup friction
- JSON mode: Structured output for downstream systems

**Output contract:**

```json
{
  "gender": "male" | "female" | null,
  "age_bucket": "young" | "middle" | "old" | null,
  "hair_color": "blonde" | "dark" | "red" | "gray" | null,
  "action_verb": "holding" | "walking" | "running" | ... | null,
  "context_descriptors": ["awkward", "nervous", ...],
  "confidence": 0.0–1.0,
  "negation_detected": false | ["gender"] | ["action"]
}
```

**Confidence is the interface:** Downstream system weights signals, doesn't trust them.

---

## Why This Fits the Constraints

**Latency (sub-100ms):**
- Two-tier approach: 70% of queries hit fast heuristic path only
- LLM path: P50 70–90ms, P95 120–180ms with caching
- Total per-query: ~1–2ms (heuristic) + optional ~100ms (LLM)
- Acceptable for interactive UI

**Offline-first desktop app:**
- No network dependency (Ollama runs locally)
- No API calls (zero privacy concern)
- Zero setup complexity (bundle Ollama binary)

**Determinism:**
- Heuristic pass is deterministic
- LLM outputs cached by normalized query string
- Same query repeated = instant response from cache

**Privacy-preserving:**
- All processing local
- No queries leave the device
- Required for sensitive footage archives

---

## Tradeoffs

### What We Accept

- **Model quality lower than frontier LLMs** — Qwen 2.5 1.5B is weaker than GPT-4
  - Trade: Acceptable quality for parsing vs. best-in-class accuracy
  - Mitigated: Confidence scores let downstream ignore weak signals

- **JSON output not guaranteed** — LLM might return malformed JSON
  - Trade: Structured output convenience vs. parsing complexity
  - Mitigated: Strict runtime validator, fallback to heuristic

- **Latency variance** — P95 can spike to 120–180ms under load
  - Trade: Performance unpredictability for offline-capability
  - Mitigated: Caching (most queries hit cache after first occurrence)

- **Negation handling is brittle** — "Not young" works, "not young but not old" breaks
  - Trade: Simple model parsing vs. perfect semantic understanding
  - Mitigated: Parser only adds positive bias, never excludes results

- **Over-confidence in inferred attributes** — Model might guess gender/age incorrectly
  - Trade: Semantic enrichment vs. perfect accuracy
  - Mitigated: Confidence scores (weak LLM signals weighted low in Phase 1)

### What We Give Up

- **Hard semantic guarantees** — Can't promise parser output is correct
- **Simple rule-based system** — More complexity than regex
- **Deterministic behavior across all queries** — Heuristic path is deterministic, LLM path has variance

---

## Failure Modes

**How this can break:**

1. **JSON output is malformed**
   - LLM returns `{"gender": "male", confidence: 0.8}` (missing quotes, wrong type)
   - Result: Parser crashes
   - Detection: Runtime JSON validation catches it
   - Mitigation: Strict schema validator, reject malformed output, fallback to heuristic

2. **Confidence scores outside 0–1**
   - LLM returns `{"confidence": 1.2}` (invalid range)
   - Result: Downstream scoring breaks
   - Detection: Validator checks 0 ≤ confidence ≤ 1
   - Mitigation: Clamp to [0, 1], log anomaly

3. **Latency spikes on concurrent queries**
   - Multiple users search simultaneously
   - Ollama queue backs up
   - P95 latency hits 300–500ms
   - Result: UI becomes sluggish
   - Detection: Monitor query latency percentiles
   - Mitigation: Rate limit, queue management, or increase model workers

4. **Negation handling fails**
   - Query: "not young but not old"
   - Parser: Returns null (confused by double negation)
   - User can't narrow results by age
   - Detection: User reports missing expected filtering
   - Mitigation: Log disagreement between regex and LLM, adjust prompt

5. **Model starts hallucinating new attributes**
   - LLM invents enum values not in schema (e.g., `gender: "androgynous"`)
   - Result: Downstream code breaks on unknown enum
   - Detection: Validator rejects unknown values
   - Mitigation: Enum coercion with rejection, retrain on clean data

6. **Cache misses cause high latency**
   - Query variations not normalized (lowercased, lemmatized)
   - Same semantic query parsed multiple times
   - Result: Latency tail increases
   - Mitigation: Aggressive cache by lowercased + normalized query, LRU eviction

7. **LLM drifts on confidence calibration**
   - Model returns low confidence on queries that should be high-confidence
   - Result: Phase 1 under-weights valid signals
   - Detection: Track correlation between confidence and result clicks
   - Mitigation: Retrain, adjust prompt, or switch model

---

## Evolution Path

### Current
- Two-tier parser (heuristic + LLM)
- Qwen 2.5 1.5B via Ollama
- In-memory LRU cache
- Basic JSON validation
- No negation handling

### Near Term
- Strict runtime validator with schema checking
- Confidence value clamping [0, 1]
- Enum coercion with rejection on unknowns
- Logging of regex vs. LLM disagreement
- Per-user or per-workflow caching

### Later
- Negation-aware parser (detect double negation, contrastive phrasing)
- Separate action categorization from verb canonicalization
  - Is there an action? (boolean)
  - What category? (categorization)
  - What verb? (advisory only)
- Fine-tune Qwen 2.5 on moment queries (domain-specific)
- Model distillation: Compress to <1B if latency becomes issue

### Alternative (Deferred)
- Upgrade to larger model (Qwen 2.5 7B, Llama 2 13B) if latency budget increases
  - Would improve accuracy but cost 5–10× latency and memory
  - Only if hardware constraints relax or Ollama optimization improves

- Multimodal parsing: Add image context
  - User selects frame + writes query
  - Model can ground query in visual context
  - Probably overkill for MVP

---

## What This Does NOT Do

This parser is a semantic normalizer, not a source of truth:

- **Does not replace Phase 1 search** — Still uses CLIP embeddings for actual retrieval
- **Does not hard-filter results** — Only biases ranking through soft confidence signals
- **Does not guarantee semantic understanding** — Confidence scores are hints, not guarantees
- **Does not handle mental states or intent** — Can't infer "thinking" vs "confused" from description alone
- **Does not resolve ambiguous queries** — "That thing" might still be ambiguous

This is exactly as intended. The parser enriches Phase 1 with semantic hints, nothing more.
