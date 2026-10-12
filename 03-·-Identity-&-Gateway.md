# 03 — Identity, API Gateway and Usage Limits

## Why it matters

Two shoppers asking “refund my last order” must not receive the same account data. Automated abuse also can exhaust infrastructure and model budgets.

### Identity and permissions

Use an **OIDC-based login** and server-side authorization. Keycloak is an example identity provider; use existing enterprise identity if available. OAuth 2.0 is an authorization framework; OIDC adds authentication and identity claims. Single sign-on is a possible user experience built on those capabilities.

```mermaid
flowchart LR
    U[User] --> IDP[OIDC identity provider]
    IDP -->|ID token / authorization flow| C[Client]
    C -->|access token| G[API gateway]
    G --> API[Backend validates token]
    API --> P[Policy / ownership check]
    P -->|allowed| O[Order API]
    P -->|denied| D[403 / no data]
```

**Enforce:** issuer, audience, signature, expiration, scopes, resource ownership and tenant boundary as appropriate. Do not rely on user ID supplied in the chat prompt.

### Controls at the edge and app

- WAF/bot protection and DDoS resilience at the edge.
- Requests-per-minute and concurrency limits by IP, user, tenant and API where appropriate.
- Daily/monthly **token** and **currency spend** quotas per account or organization.
- Gateway request-size limits and app-level model/output-token ceilings.
- Clear **429** feedback and backoff rather than infinite retries.

| Control | Example policy (design placeholder) |
|---|---|
| Chat frequency | 20 requests/minute per user |
| Inference budget | Tokens/day by plan |
| High-risk mutations | Tighter limit + confirmation |
| Unauthenticated traffic | Cannot access orders or refunds |

These values are **proposed examples**, not limits specified in the transcript.

**Next:** [[04-AI-Guardrails-and-Safety]] · [[08-Agent-Tools-and-Human-Handoff]]
