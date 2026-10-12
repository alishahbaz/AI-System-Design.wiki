# 13 — Production Readiness Checklist

Mark each control complete only with evidence (test output, configuration, runbook or approved decision).

## Product, scope and numbers

- [ ] FAQ, orders, refunds, catalog and human escalation are defined and owned.
- [ ] User counts, RPS, peak factors, token/request and cost model are measured.
- [ ] P95, availability, freshness, privacy and cost SLOs have signed-off definitions.

## Identity, security and privacy

- [ ] OIDC authentication and server-side authorization are tested.
- [ ] WAF, rate limits, token budgets and abuse alerts are active.
- [ ] Prompt injection and data exfiltration tests cover users, documents and tools.
- [ ] Refunds/discounts cannot bypass deterministic backend controls.
- [ ] Logs and prompts are minimized, protected and retention-controlled.

## Knowledge and routing

- [ ] Intent routing has accuracy tests and an uncertainty path.
- [ ] Cached responses are limited to safe, scoped, versioned intents.
- [ ] Document updates trigger targeted reindex and cache invalidation.
- [ ] Live prices and account status use trusted APIs.
- [ ] Model selection is benchmarked on quality, cost, latency and compliance.

## Reliability and operations

- [ ] Provider fallback is exercised under real quota/outage simulation.
- [ ] Background work uses bounded queues, retry limits and dead-letter handling.
- [ ] API autoscaling, load balancing and downstream bottlenecks are load-tested.
- [ ] Monitoring covers latency, TTFT, errors, cost, correctness and safety.
- [ ] Alerts, runbooks, on-call roles, rollback and recovery drills exist.
- [ ] CI/CD gates, IaC controls and staged releases are tested.

## Go / no-go

```mermaid
flowchart TD
    READY[Launch review] --> S{Security and privacy pass?}
    S -->|no| STOP[Do not launch]
    S -->|yes| Q{Accuracy and safety evals pass?}
    Q -->|no| STOP
    Q -->|yes| L{Load, fallback and recovery pass?}
    L -->|no| STOP
    L -->|yes| A{Owners approve residual risks?}
    A -->|no| STOP
    A -->|yes| GO[Progressive rollout + monitoring]
```

**Related:** [[01-Scenario-and-Requirements]] · [[10-Observability-and-Evaluation]] · [[11-Deployment-Scaling-and-Recovery]]
