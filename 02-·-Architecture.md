# 02 — High-Level Architecture

The production architecture uses **distinct control paths** for identity, request screening, routing, knowledge retrieval, live business actions, model inference, output checks and human intervention.

```mermaid
flowchart TB
    UI[React web or mobile client] --> OIDC[OIDC login]
    OIDC --> EDGE[WAF / ingress / API gateway]
    EDGE --> API[FastAPI application / load-balanced instances]
    API --> IG[Input validation and guardrails]
    IG --> ROUTE[Policy-aware intent router]
    ROUTE -->|public stable FAQ| CACHE{Semantic cache hit?}
    CACHE -->|yes| SAFE[Output validation and policy checks]
    CACHE -->|no| RAG[Retrieval / RAG]
    ROUTE -->|knowledge question| RAG
    ROUTE -->|account or order action| TOOLS[Authorized commerce APIs]
    ROUTE -->|dispute / sensitive case| HUMAN[Human support]
    ROUTE -->|complex reasoning| MG[Model gateway]
    RAG --> MG
    MG --> L1[Primary model]
    MG --> L2[Backup model]
    L1 --> SAFE
    L2 --> SAFE
    TOOLS --> SAFE
    SAFE --> API
    API --> UI
    DOC[Policy PDFs / manuals] --> ING[Ingestion + chunking + embeddings]
    ING --> V[(Vector index)]
    V --> RAG
    DOC --> EVT[Change event / reindex job]
    EVT --> ING
    EVT --> INV[Cache invalidation]
    INV --> CACHE
    API -. metrics / traces .-> OBS[Monitoring / evaluation / alerts]
    MG -. usage and failures .-> OBS
```

## Who owns what?

| Component | Responsibility | Failure behavior |
|---|---|---|
| WAF + API gateway | Abuse filtering, quotas, request entry | Reject or rate-limit excess traffic |
| Identity/authorization | Identify caller and enforce entitlements | Deny by default |
| Router | Choose FAQ/RAG/tool/model/human path | Escalate if ambiguous and high-risk |
| Semantic cache | Serve approved, stable public answers | Fall back to retrieval/model on miss |
| RAG + vector store | Retrieve versioned knowledge | Admit uncertainty if evidence unavailable |
| Tool layer | Live prices and order/refund actions | No mutation without server-side checks |
| Model gateway | Provider selection, retries, budgets | Bounded fallback / graceful degradation |
| Output checks | Validate data, privacy and action claims | Redact, block or escalate |
| Observability | Trace quality, cost, errors and latency | Alert on policy-defined thresholds |

## Request-flow example

```mermaid
sequenceDiagram
    participant User
    participant Gateway
    participant Router
    participant Orders as Order API
    participant Model as Model gateway
    User->>Gateway: Where is my last order?
    Gateway->>Router: Authenticated request + user identity
    Router->>Orders: Read order with scoped authorization
    Orders-->>Router: Current status
    Router->>Model: Optional natural-language rendering
    Model-->>Router: Response draft
    Router-->>Gateway: Validated status-only response
    Gateway-->>User: Order update
```

The diagram is a **reference design**, not a claim that each product or technology is mandatory. Internal authorization is enforced at the commerce API even if the gateway already verified authentication.

**Deeper pages:** [[03-Identity-Gateway-and-Limits]] · [[05-Routing-and-Model-Selection]] · [[11-Deployment-Scaling-and-Recovery]]
