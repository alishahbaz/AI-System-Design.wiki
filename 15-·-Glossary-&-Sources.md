# 15 — Glossary and Source Notes

## Glossary

| Term | Meaning |
|---|---|
| HLD | High-level architecture: components and interactions |
| LLD | Low-level design: contracts, schemas, algorithms and deployment choices |
| OIDC | OpenID Connect; identity layer commonly built on OAuth 2.0 |
| WAF | Web application firewall |
| RPS | Requests per second |
| P95 | 95th percentile: 95% of measured observations at or below this value |
| RAG | Retrieval-augmented generation, grounding output in retrieved knowledge |
| Semantic cache | Reuse of similar-query answers under eligibility/freshness constraints |
| CDC | Change data capture, commonly for database data changes |
| HITL | Human in the loop |
| TTFT | Time to first token |
| SLO / SLI | Service-level objective / indicator |
| IaC / CI/CD | Infrastructure as code / continuous integration and delivery |
| SSE | Server-Sent Events, one-way HTTP event streaming |
| Idempotency | Repeating an operation without repeating its external effect |

## Transcript mapping

| Source video time (approx.) | Wiki pages |
|---|---|
| 00:00–05:55 — prototype, design and sizing | [[01-Scenario-and-Requirements]], [[02-Architecture-Overview]] |
| 05:58–10:55 — authentication and limits | [[03-Identity-Gateway-and-Limits]] |
| 10:56–13:59 — input/output guardrails | [[04-AI-Guardrails-and-Safety]] |
| 14:00–17:12 — semantic cache | [[06-Semantic-Caching]] |
| 17:13–21:03 — data freshness / CDC | [[07-RAG-and-Data-Freshness]] |
| 21:04–23:14 — human escalation | [[08-Agent-Tools-and-Human-Handoff]] |
| 23:15–30:05 — model routing and cost | [[05-Routing-and-Model-Selection]] |
| 30:06–35:15 — provider failure, queuing | [[09-Model-Gateway-and-Resilience]] |
| 35:16–39:15 — observability | [[10-Observability-and-Evaluation]] |
| 39:16–42:55 — delivery, scaling and streaming | [[11-Deployment-Scaling-and-Recovery]] |

## Source quality and editorial clarifications

This wiki is a **restructured teaching resource** derived from the user-supplied video transcript; it is **not** an independently audited vendor specification. Transcript speech recognition appears to contain name/product transcription errors. We normalize common technical terms (RAG, Qdrant, Keycloak, LiteLLM, SSE) where the intended technology is reasonably clear, but we do not assert uncertain model names or prices as facts.

- The transcript states 50,000 requests/day and discusses a 10× peak; the implied baseline is **0.58 average RPS** and **~5.8 peak RPS**, correcting its inconsistent spoken arithmetic.
- **3 billion monthly tokens** is presented as a scenario number, not a proven calculation.
- The transcript's car dealership story and supposed legal enforceability are **anecdotal and unverified**; the architectural lesson is that a chatbot response must never become unilateral transaction approval.
- The phrase “CDC event” for changed PDFs is more generally a **content-change event**, as explained in [[07-RAG-and-Data-Freshness]].
- Tool choices, example limits, schemas and checklists include **clearly labeled editorial extensions** for practical implementation.

**Return:** [[Home]]
