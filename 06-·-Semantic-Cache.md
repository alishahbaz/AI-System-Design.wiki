# 06 — Semantic Caching Without Stale Answers

A semantic cache can match two differently worded questions with similar meaning, reducing repeated model calls. **Only reuse answers where sharing and freshness are safe.**

```mermaid
flowchart TD
    Q[Question] --> I{Public / stable / cache-eligible?}
    I -->|no| LIVE[Retrieve live data or tool execution]
    I -->|yes| LOOK[Semantic lookup]
    LOOK -->|qualified hit| CHECK[Check policy version / TTL / scope]
    CHECK -->|valid| HIT[Serve validated answer]
    CHECK -->|invalid| MISS[Fresh RAG / inference]
    LOOK -->|miss| MISS
    MISS --> STORE[Store safe response with metadata]
    STORE --> RESP[Return response]
    LIVE --> RESP
```

## Eligibility rules

| Candidate | Cache? | Explanation |
|---|---|---|
| Generic payment-method FAQ | Usually | Public, stable wording |
| Public return policy | Conditional | Require policy version and invalidation |
| User order status | No shared answer cache | Personal and fast-changing |
| Item price and inventory | Prefer live APIs | Can change frequently |
| Refund / cancel command | Never reuse completed action response | Mutation must execute and be verified |

### Suggested cache-key metadata

`tenant`, `locale`, `intent`, `policy_version`, `knowledge_version`, `access_scope`, `model_or_prompt_version`, expiration time. Configure similarity thresholds using offline evaluation; the transcript's **90% similarity** is illustrative, not a universal safe threshold.

### Invalidation

On document/policy updates, invalidate affected cache entries and update the vector index. Version-aware lookup is useful even if invalidation messages are delayed.

**Related:** [[07-RAG-and-Data-Freshness]] · [[05-Routing-and-Model-Selection]]
