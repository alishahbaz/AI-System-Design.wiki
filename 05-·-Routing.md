# 05 — Intent Routing and Model Selection

**Minimum sufficient intelligence:** solve simple, predictable requests with rules or services; introduce retrieval, small models and advanced reasoning only when needed.

```mermaid
flowchart TD
    REQ[Customer request] --> INT[Intent classifier + risk policy]
    INT -->|greeting| RULE[Deterministic response]
    INT -->|order status / price| API[Live domain API]
    INT -->|stable general FAQ| CACHE[Semantic cache or RAG]
    INT -->|policy explanation| SMALL[RAG + fit-for-purpose model]
    INT -->|multi-step reasoning| BIG[More capable model]
    INT -->|dispute / high-stakes| HUMAN[Human handoff]
    INT -->|uncertain| SAFE[Clarify or escalate]
```

| Intent | Preferred route | Reason |
|---|---|---|
| “Thanks” | Rule-based | No meaningful model work |
| “Track order 123” | Scoped order API | Must be live and user-specific |
| “What is the return policy?” | Approved RAG or eligible cache | Grounded in versioned policy |
| “Explain split-shipment refund” | Reasoning model + evidence/tools | Multi-step complexity |
| “I dispute this charge” | Human review | High stakes, customer relationship |

### Model selection gates

Evaluate task accuracy, privacy, latency, token cost, deployment region, provider quotas, tool-calling reliability and licensing. Model brands mentioned in the transcript are **examples, not endorsements or frozen recommendations**; benchmark current candidates with your own dataset.

### Guarded fallback

If a smaller model fails confidence or policy checks, retry through a stronger permitted model or ask for clarification. A confidence score alone is not proof of correctness; use evaluated thresholds and human review for sensitive cases.

**Related:** [[06-Semantic-Caching]] · [[09-Model-Gateway-and-Resilience]]
