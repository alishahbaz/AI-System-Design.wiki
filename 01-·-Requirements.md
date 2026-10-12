# 01 — Scenario, Requirements and Capacity

## From proof of concept to production

A React + FastAPI + LLM + basic RAG demo impresses the fictional Blipcard CEO, who asks for rollout to **10,000 users**. That user count alone is not a concurrency or scalability requirement.

### Functional requirements

| Capability | Example | Important dependency |
|---|---|---|
| Knowledge Q&A | Explain return policy | Approved and current documents |
| Order tracking | Where is my order? | Authenticated order-service lookup |
| Refund request | Return my last order | Entitlements and transaction policy |
| Shopping guidance | Help find a phone | Current catalog and pricing APIs |
| Escalation | Billing dispute | Human-support handoff |

### Non-functional requirements (illustrative transcript targets)

| Quality | Target / constraint | How to validate |
|---|---|---|
| Latency | P95 response latency < 3 seconds | Measure on representative load; specify streaming metric separately |
| Availability | 99.9% service uptime | Define service boundary, measurement window and excluded maintenance |
| Privacy | No unauthorized PII disclosure | Access-control tests, red-team cases and monitoring |
| Cost | Monthly spend budget mentioned as **3 lakh** (currency unspecified) | Provider usage accounting and alerts |
| Peak resilience | Handle burst traffic and model throttling | Load, stress and failover testing |

### Back-of-the-envelope sizing

Assume **10,000 daily active users × 5 requests/user/day**:

- **50,000 requests/day**.
- **Average:** 50,000 ÷ 86,400 ≈ **0.58 requests/second**.
- **10× burst:** ≈ **5.8 requests/second** (round to 6 RPS).
- Concurrency depends on request duration, not registered-user count. At 6 RPS with 3-second average service time, a rough in-flight estimate is 18 (Little's Law), but streaming and backend durations may differ.
- The transcript mentions **3 billion tokens/month**; that figure **cannot be derived** from the stated request volume without tokens/request and other assumptions. At 50,000 requests/day × 30 days, it would imply 2,000 tokens/request.

```mermaid
flowchart TD
    A[10,000 daily users] --> B[5 requests per user per day]
    B --> C[50,000 requests / day]
    C --> D[0.58 average RPS]
    D --> E[10x burst assumption]
    E --> F[5.8 peak RPS]
    F --> G[Load test model and tool calls]
```

## Questions to resolve before implementation

Define DAU versus total accounts, burst shape, conversation lengths, token distributions, interactive versus background work, regional demand, P95 definition, acceptable errors, privacy jurisdiction, and who can approve refunds. Document actual measurements before committing to capacity and cost budgets.

**Next:** [[02-Architecture-Overview]] · [[13-Production-Readiness-Checklist]]
