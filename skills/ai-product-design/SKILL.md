---
name: ai-product-design
description: Domain track for AI-native end-user applications (RAG, chat/voice agents, copilots, generative media apps). Covers streaming/latency UX, evals, guardrails, and inference unit economics.
---

# AI Product Design Domain Track

Loaded when `projectDNA.medium` is `ai-product` (AI-first end-user applications such as RAG assistants, autonomous/copilot workflows, voice/multimodal agents, or generative media apps). Use alongside `market-research`, `design-outline`, and `design-deep-dive`.

## Domain Lenses

### 1. AI Interaction & Latency UX
- **Streaming & Perceived Latency:** Token streaming, progress/step indicators for multi-step tool calls, cancellation/interrupt controls, and graceful timeout handling.
- **Human-in-the-Loop & Trust:** Editable outputs, inline citations/source grounding (for RAG), confidence/uncertainty cues, diff/preview before side effects, and easy undo/regenerate.
- **Cold-Start & Prompting Ergonomics:** Starter prompts, structured inputs/controls alongside freeform chat, and persistent memory/context visibility so users know what the AI remembers.

### 2. Evaluation & Quality Rubrics
- **Offline Evals & Golden Datasets:** Concrete input/expected-output test suites covering happy paths, edge cases, and adversarial prompts before shipping changes.
- **Online Feedback Loops:** Explicit (thumbs up/down, regenerate, user edits) and implicit (abandonment, copy/accept rate) quality signals.

### 3. Guardrails, Safety & Failure Modes
- **Hallucination & Grounding Boundaries:** Strict retrieval-grounding rules, "I don't know" fallback behavior, and deterministic validation for structured outputs.
- **Security & Privacy:** Prompt-injection boundaries (untrusted data vs. instructions), PII redaction/retention policies, and clear data-training disclosures.

### 4. Inference Unit Economics & Model Lifecycle
- **Cost Per User Action:** Token/compute budget per session, prompt/context caching, tiered model routing (fast/cheap vs. heavy reasoning), and rate/quota limits for free vs. paid tiers.
- **Model Portability:** Abstraction so models/prompts can be upgraded or swapped without breaking downstream UX.
