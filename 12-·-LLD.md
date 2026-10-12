# 12 — Low-Level Design (Implementation Contract)

The source distinguishes **high-level design** (boxes and communication) from **low-level design** (implementation choices inside each box). These sketches are **recommended extensions** of the transcript, not a documented existing codebase.

## Suggested bounded components

| Component | Required contract | Tests |
|---|---|---|
| `Authenticator` | Principal, tenant, scopes, expiration | Bad issuer/expired token |
| `RequestLimiter` | User/IP/tenant budgets and 429 behavior | Parallel burst, token exhaustion |
| `IntentRouter` | Typed intent + risk + approved route | Confusion between info and mutation |
| `CachePolicy` | Eligibility, namespace, version and TTL | No cross-user leakage, stale update |
| `Retriever` | Scoped, versioned relevant passages | Access and freshness filtering |
| `ToolExecutor` | Server authorization, confirmation, idempotency | Unauthorized order and replay |
| `ModelGateway` | Provider, timeout, cost and fallback semantics | Outage, timeout and 429 |
| `ResponseValidator` | Citation / data / action checks | PII leak and false commitment |
| `HandoffService` | Case creation and safe context | Escalation and PII controls |

## Suggested response envelope

```json
{
  "request_id": "example-id",
  "intent": "order_status",
  "status": "completed",
  "response": "Your order is on its way.",
  "evidence": [{"source_id": "orders-api", "version": "live"}],
  "tool_actions": [{"name": "get_order", "outcome": "success"}],
  "human_handoff": false
}
```

This is an **illustrative schema**. Sensitive fields and internal traces should not be returned to clients.

## Example orchestrator decision logic

```text
validate_identity_and_rate_limit(request)
classify_intent_and_risk(request)
if sensitive_or_unresolvable: handoff_or_clarify()
elif live_account_data: authorize_then_call_domain_api()
elif cache_eligible: query_versioned_cache_or_grounded_RAG()
else: route_approved_model_through_gateway()
validate_response_and_record_safe_metrics()
```

## Design values to record, not guess

Chunk size and overlap; embedding version; region, replica and recovery topology; cache threshold, TTL and access segmentation; prompts and tool schemas; provider retry limits; idempotency window; telemetry retention; RTO/RPO; auth claims; SLO thresholds.

**Related:** [[02-Architecture-Overview]] · [[13-Production-Readiness-Checklist]]
