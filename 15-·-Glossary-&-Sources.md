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


## Source quality and editorial clarifications

This wiki is a **restructured teaching resource** derived from the user-supplied video transcript; it is **not** an independently audited vendor specification. Transcript speech recognition appears to contain name/product transcription errors. We normalize common technical terms (RAG, Qdrant, Keycloak, LiteLLM, SSE) where the intended technology is reasonably clear, but we do not assert uncertain model names or prices as facts.

- The transcript states 50,000 requests/day and discusses a 10× peak; the implied baseline is **0.58 average RPS** and **~5.8 peak RPS**, correcting its inconsistent spoken arithmetic.
- **3 billion monthly tokens** is presented as a scenario number, not a proven calculation.
- The transcript's car dealership story and supposed legal enforceability are **anecdotal and unverified**; the architectural lesson is that a chatbot response must never become unilateral transaction approval.
- The phrase “CDC event” for changed PDFs is more generally a **content-change event**, as explained in [[07-RAG-and-Data-Freshness]].
- Tool choices, example limits, schemas and checklists include **clearly labeled editorial extensions** for practical implementation.

**Return:** [[Home]]
