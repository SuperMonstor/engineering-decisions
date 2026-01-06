# Moment: Clip Search Engine

## What This Project Is

A search engine for personal video archives. Users upload video files from their hard drives. The system extracts frames, generates CLIP embeddings, detects attributes (faces, objects, scenes), and lets users search their entire library using natural language queries.

Example: "person holding a cup in an outdoor setting" finds relevant clips across all indexed videos.

## Core Pipeline

1. **Index** - Process video files:
   - Extract frames (semantic sampling, not just fixed intervals)
   - Generate CLIP embeddings for each frame
   - Detect attributes (faces, scenes, objects)
   - Store in vector database (Qdrant) + metadata in SQLite

2. **Search** - Two-phase retrieval:
   - Phase 1: CLIP similarity search + attribute filtering
   - Phase 2: Temporal verification (confidence scoring across consecutive frames)

3. **Retrieve** - Return ranked clips with:
   - Confidence scores
   - Timestamp ranges
   - Matching attributes and query signals

## Why This Matters

Personal video archives are massive and unorganized. Users have hundreds of hours on hard drives with no easy way to find specific moments. Existing solutions (YouTube, cloud platforms) don't handle local files or privacy-sensitive content. This system fills that gap.

## Technical Constraints

- **Scale**: Start with single videos, evolve to multi-hour files and multiple videos
- **Latency**: Search should return results in < 5 seconds for typical queries
- **Cost**: CLIP inference is the bottleneck; optimize frame sampling to reduce embeddings
- **Privacy**: All processing local; no external API calls for sensitive content
- **Hardware**: Works on consumer hardware (laptop with optional GPU for faster indexing)

## What We're Validating

This repo documents the key technical decisions that make this work:
- How to sample frames intelligently (not every frame)
- How to structure vector search for relevance
- How to handle temporal context (clips, not just frames)
- How to scale from proof-of-concept to production
- What tradeoffs we accept and why

---

**Decisions in this folder cover the architecture and evolution of Moment.**
