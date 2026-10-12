# 10 — Observability, Evaluation and Alerting

Production quality cannot be determined from the absence of complaints. Instrument performance, cost, correctness, abuse and business outcomes.

```mermaid
flowchart LR
    API[API / tools / model gateway] --> TRACE[Traces + metrics + structured logs]
    TRACE --> DASH[Service dashboard]
    TRACE --> EVAL[Online and offline evals]
    DASH --> ALERT[Policy-based alerts]
    EVAL --> ALERT
    ALERT --> ONCALL[Engineering / security / support]
```

| Indicator | What to observe |
|---|---|
| P50/P95/P99 latency | End-to-end response, tool latency and model latency |
| Time to first token | Streaming responsiveness; separate from completion latency |
| Availability / errors | Request success, timeouts, 429s, fallback rate |
| Token and spend | Input/output tokens, cost per intent, tenant and provider |
| Retrieval health | Recall/relevance, stale-index hits, missing evidence |
| Safety | Injection detections, blocked disclosures, denied tool attempts |
| Agent quality | Correct tool selection, successful tasks, escalation outcomes |
| Business | Resolution rate, handoff satisfaction, repeat contacts |

## Evaluation strategy

Create a representative test set for FAQs, shipping/order access, refunds, stale policy changes, multi-step queries, prompt injection and provider failure. Test before release and sample redacted production traces for recurring evaluation. Do not place PII or secrets into telemetry by default.

**Example target from transcript:** P95 under 3 seconds. Alert when a defined threshold breaches for a defined duration; ensure pages are actionable and linked to runbooks. Datadog, New Relic, LangSmith and MLflow are cited as potential tooling categories.

**Related:** [[13-Production-Readiness-Checklist]] · [[11-Deployment-Scaling-and-Recovery]]
