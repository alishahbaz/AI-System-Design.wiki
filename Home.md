# Production-Ready AI System Design

> A practical, visual GitHub Wiki for turning an e-commerce AI chatbot prototype into a dependable production service.

**Case study:** Blipcard's shopping assistant (FAQ, order tracking, refunds, shopping and human escalation). **Source:** supplied 43-minute educational transcript. Examples and numerical targets reflect the scenario; they are not independently validated production requirements.

## Start here

1. [[01-Scenario-and-Requirements]] — business needs, SLIs/SLOs and capacity assumptions.
2. [[02-Architecture-Overview]] — end-to-end system and data flows.
3. [[03-Identity-Gateway-and-Limits]] — authentication, authorization and abuse controls.
4. [[04-AI-Guardrails-and-Safety]] — prompt-injection defense and privacy.
5. [[05-Routing-and-Model-Selection]] — use the least costly capability that works.
6. [[06-Semantic-Caching]] — control cost without returning incorrect information.
7. [[07-RAG-and-Data-Freshness]] — trustworthy retrieval and knowledge updates.
8. [[08-Agent-Tools-and-Human-Handoff]] — safe transactions and escalation.
9. [[09-Model-Gateway-and-Resilience]] — provider failure and spikes.
10. [[10-Observability-and-Evaluation]] — monitor and evaluate production behavior.
11. [[11-Deployment-Scaling-and-Recovery]] — queueing, delivery and recovery.
12. [[12-Low-Level-Design]] — component contracts and implementation patterns.
13. [[13-Production-Readiness-Checklist]] — practical launch gates.
14. [[14-Tradeoffs-and-Interview-Questions]] — architectural reasoning.
15. [[15-Glossary-and-Source-Notes]] — terminology, transcript caveats and attribution.

## Architecture at a glance

```mermaid
flowchart LR
    U[Shopper / React UI] --> I[OIDC sign-in]
    I --> G[WAF / API gateway / rate limits]
    G --> A[FastAPI application]
    A --> IN[Input safety checks]
    IN --> R[Intent router / orchestrator]
    R --> C[Eligible FAQ semantic cache]
    R --> K[RAG and knowledge store]
    R --> T[Authorized commerce APIs]
    R --> H[Human agent]
    R --> M[Model gateway]
    K --> M
    M --> P[Primary LLM]
    M --> B[Fallback LLM]
    C --> OUT[Output validation]
    T --> OUT
    M --> OUT
    OUT --> U
```

**Design principle:** calling an LLM API is a prototype; production engineering adds reliable identity, safety, freshness, performance, cost control, operational visibility and recovery.

**Navigation:** [[02-Architecture-Overview]] · [[13-Production-Readiness-Checklist]] · [[15-Glossary-and-Source-Notes]]