# 08 — Agent Tools and Human-in-the-Loop

Agentic tasks interact with order, catalog, cancellation and refund services. The LLM may **propose** a tool call; backend policy determines whether the action is permitted.

```mermaid
sequenceDiagram
    participant Shopper
    participant Router
    participant Policy as Authorization / policy service
    participant Commerce as Commerce API
    participant Agent as Human agent
    Shopper->>Router: Refund my last order
    Router->>Policy: Check identity, ownership, eligibility, limits
    alt Low-risk, explicitly allowed
        Policy-->>Router: Authorized action scope
        Router->>Shopper: Confirm requested refund
        Shopper->>Router: Confirm
        Router->>Commerce: Refund (idempotency key)
        Commerce-->>Router: Committed result / failure
        Router-->>Shopper: Accurate transaction status
    else Dispute / exception / sensitive case
        Router->>Agent: Transfer context safely
        Agent-->>Shopper: Human follows up
    end
```

### Human-escalation triggers

High-stakes billing disputes, unhappy customers requesting cancellation, loyalty/retention exceptions, ambiguous authorization and transactions outside preapproved limits should enter a human-managed workflow where appropriate. The transcript strongly recommends human assistance for membership cancellation; exact escalation boundaries are a **business-policy decision**.

### Tool execution rules

- Check caller identity **and resource ownership** every time.
- Use service-side pricing and eligibility; never use assistant prose as approval.
- Require explicit confirmation before consequential mutation.
- Use idempotency keys, clear transaction receipts and audit events.
- Provide human agents a concise, privacy-appropriate case summary and status.

**Related:** [[04-AI-Guardrails-and-Safety]] · [[12-Low-Level-Design]]
