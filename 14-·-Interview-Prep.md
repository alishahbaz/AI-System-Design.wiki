# 14 — Tradeoffs and Interview Questions

## Decision matrix

| Choice | Advantage | Tradeoff / mitigation |
|---|---|---|
| Deterministic rule vs LLM | Cheap, fast, predictable | Less flexible; use tested classifier for ambiguous cases |
| Semantic cache vs fresh inference | Lower cost/latency | Stale or cross-scope answers; restrict and version |
| Small model vs powerful model | Lower serving cost | Potential quality gap; benchmark and escalate |
| Shared provider vs fallback | Simple initial integration | Provider outage/quotas; plan secondary route |
| Synchronous vs queued work | Immediate response | Long tasks block resources; use async queue |
| AI resolution vs human handoff | High automation | Sensitive disputes need oversight and empathy |

## Interview questions

1. What additional information do you need beyond “10,000 users” to size the system?
2. How would you prevent one shopper from retrieving another shopper's order?
3. When should an answer be served from semantic cache—and when must it not?
4. A policy changes from 30 to 7 days: how do you update retrieval and cached answers?
5. What prevents a prompt-injection message from creating an unauthorized discount?
6. How do you decide whether to use rules, a classifier, a smaller LLM or a stronger LLM?
7. How would you recover when the primary model provider returns 429s?
8. What is the difference between 99.9% availability and a 99.9% request success rate?
9. How do you avoid duplicate refunds when retries occur?
10. Which offline and online evaluations show that an agent behaves correctly?
11. How would you absorb a 20× traffic spike without overloading downstream systems?
12. What observability would tell you a chatbot is wrong even before a customer complains?

**Study route:** [[01-Scenario-and-Requirements]] → [[02-Architecture-Overview]] → [[13-Production-Readiness-Checklist]]
