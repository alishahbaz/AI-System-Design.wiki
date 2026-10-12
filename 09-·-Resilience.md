# 09 — Model Gateway, Fallback and Load Spikes

A model gateway gives the application one controlled interface to inference providers and centralizes provider routing, quotas, key management, retry policy and usage accounting.

```mermaid
flowchart TD
    R[Orchestrator] --> G[AI model gateway]
    G --> B{Budget / concurrency / policy allowed?}
    B -->|no| DEG[Graceful degradation / user feedback]
    B -->|yes| P[Primary provider]
    P -->|success| OK[Validated result]
    P -->|eligible outage / throttle| F[Bounded fallback]
    F --> S[Secondary provider]
    S -->|success| OK
    S -->|failure| DEG
```

**Examples from the discussion:** LiteLLM and other vendor gateways; OpenAI as a primary model and Anthropic as a backup. This is an architectural pattern, not a requirement to use any particular provider.

## Resilience decisions

| Risk | Mitigation | Caveat |
|---|---|---|
| Provider outage | Pretested fallback provider | Different output, tokenization and privacy terms |
| HTTP 429 / throttling | Concurrency caps, backoff, workload shedding | Do not retry indefinitely |
| Sudden 20× event traffic | Autoscale workers, reserve capacity and prioritize requests | Provider quota is a separate bottleneck |
| Long-running agents | Queue with worker pool and task status | Bound work and handle cancellation |
| Provider key exposure | Store credentials in secret manager / gateway | Keep access least-privileged |

### Availability math

For a 30-day month: **99.9% availability allows about 43.2 minutes of downtime** (`30 × 24 × 60 × 0.001`). Failover can improve resilience but does **not** guarantee a five-nines outcome. Retries and fallback must preserve tool execution safety, idempotency and data residency.

**Related:** [[11-Deployment-Scaling-and-Recovery]] · [[10-Observability-and-Evaluation]]
