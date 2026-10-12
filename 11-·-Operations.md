# 11 — Deployment, Autoscaling, Queues and Recovery

## Request vs background work

Fast, user-facing requests should avoid being blocked by minutes-long jobs. Offload eligible tasks to a durable queue and workers; give users a job reference and progress updates.

```mermaid
flowchart TB
    USER[Client] --> EDGE[WAF + load balancer]
    EDGE --> APP[Horizontally scaled API pods]
    APP -->|short request| MODEL[Models / live APIs]
    APP -->|long task| Q[(Durable message queue)]
    Q --> W[Worker pool]
    W --> MODEL
    W --> RESULTS[(Job state / result store)]
    APP --> RESULTS
    CI[GitHub Actions / GitLab / Jenkins] --> DEPLOY[Staged deployments]
    IAC[Terraform] --> DEPLOY
    DEPLOY --> APP
    OBS[Monitoring] -.-> APP
    OBS -.-> W
```

## Delivery pipeline

1. Use infrastructure as code for reproducibility and peer review.
2. Run unit, integration, security, AI-evaluation and performance checks.
3. Deploy to staging with production-like dependencies and realistic workloads.
4. Release progressively (canary/rolling, where applicable) with rollback triggers.
5. Validate RAG index versions, cache invalidation and tool authorizations.
6. Document incident response, secret rotation, provider failover and data recovery.

### Streaming

Server-Sent Events (SSE) can stream tokens or progress for responsive experiences; measure **time to first token** separately from total completion time. Use clear cancellation and timeout behavior.

### Scaling boundaries

Scale stateless API instances independently from queue consumers. Verify database connection pools, vector-store capacity, model-provider throughput/rate limits and external commerce APIs: autoscaling app pods alone cannot remove those bottlenecks.

**Related:** [[09-Model-Gateway-and-Resilience]] · [[13-Production-Readiness-Checklist]]
