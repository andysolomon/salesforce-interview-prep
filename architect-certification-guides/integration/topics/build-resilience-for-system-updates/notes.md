# Build resilience for system updates

Source: `slides.pdf` in this folder, read via OCR (28 pages, OCR clean; p-21 is a flow diagram, readable enough). Per-pattern resilience factors, plus 4 scenarios (Cosmic Belle, B2B beauty supplier, ERP that goes offline for updates).

## 1. Decision

- "The remote system goes down (maintenance, updates, timeouts). How do we make this integration self-correct without duplicates or lost data?"
- "Make this existing integration resilient: what to change in keys, ordering, retries, replay, timeouts?"

## 2. Decision rules

### Factors to design for, by pattern (p-05)

| Pattern | Recovery | Timeliness | State management | Reliable messaging | Middleware |
|---|---|---|---|---|---|
| Request & Reply | x | x | x | | |
| Fire & Forget | x | x | x | x | |
| Batch Data Sync | x | x | x | | x |
| Remote Call-In | x | x | x | x | |

### Request & Reply (p-06, p-07)
| Factor | Rule | Page |
|---|---|---|
| Recovery | Don't commit in Salesforce until success reply; retry if needed | p-06 |
| Timeliness | Apex callout timeout configurable up to 120 s; don't block a UI user; mind sync governor limits; avoid more than 10 transactions running over 5 s each (concurrent long-running limit) | p-06 |
| State | Track with keys: Salesforce master → remote stores SF Id or surrogate key; remote master → SF stores remote key | p-07 |

### Fire & Forget (p-08 to p-10)
| Factor | Rule | Page |
|---|---|---|
| Recovery | Apex callout: custom retry; Outbound Messaging: auto retry up to 24 h without positive ack; Platform Events: remote initiates retries | p-08 |
| Timeliness | OM must be acked within 24 h or it expires; PE published to bus without waiting for ack; high-volume events kept 72 h; replay by Replay ID; CometD client can fetch past events | p-08 |
| State | Keys as above; if remote is master, SF sends a unique ID in the call and remote calls back to stamp its own identifier on the record | p-09 |
| Reliable messaging | Apex: process positive ack + custom retry in Salesforce, or remote uses JMS/MQ; OM: retries 24 h, extendable to 7 days via support; PE: bus persists events, subscriber replays | p-10 |

### Batch Data Sync (p-11 to p-13)
| Factor | Rule | Page |
|---|---|---|
| Recovery | CDC: remote retries via Replay ID; ETL: restart on failed read; failed records → immediate restart or next run; delayed restart to triage data | p-11 |
| Timeliness | Keep batch loads out of business hours to avoid data contention (user update or batch fails); segment data with record types / filters | p-12 |
| State | Surrogate keys between systems; Remote Call-In for transaction management across SF entities | p-12 |
| Middleware | Must do ETL, support Bulk API, ideally `getUpdated()`; nice to have encryption, signing, reliable delivery, transaction management, routing | p-13 |

### Remote Call-In (p-14, p-15)
| Factor | Rule | Page |
|---|---|---|
| Recovery | Custom retry with idempotent design; PE subscribers replay within the window | p-14 |
| Timeliness | Session timeout (inactivity) and query timeout apply to SOAP API and Apex web services; each SOQL query times out at 120 s | p-14 |
| State | Keys as above | p-15 |
| Reliable messaging | Remote must implement it; REST and SOAP APIs have no built-in reliable-messaging protocol | p-15 |

### Cross-cutting rules (p-04)
- Commit after success; retries plus a configured timeout for Apex callouts.
- Store the other system's unique ID and check it before acting, to prevent duplicates.
- Callers into Salesforce over REST/SOAP need their own reliable messaging.

## 3. Questions to ask first
1. Pattern and tool; who is master for this record?
2. What failure is expected (planned downtime, timeouts, dropped connections) and how long can it last? (Compare with 24 h OM, 72 h event retention.)
3. Is there a unique key on both sides (external ID field, surrogate key)? Can the target upsert?
4. Is a user waiting (UI) or is it batch?
5. When do batch windows run relative to business hours?
6. Can the caller retry safely (idempotency)?

## 4. Eval scenarios
- Nightly ETL inserts SF orders into ERP with SQL INSERT; ERP often offline for updates; IT re-keys failures by hand; keep the ETL tool → keep Batch Data Sync; add an `ERP Order ID` field on Order; extract only orders where it's blank; switch INSERT to UPSERT keyed by SF record Id; write the ERP ID back from the response; next run self-heals (p-19 to p-21).
- LWC with two buttons: save account, then a separate button for a sync REST callout to ERP; ERP times out; users skip the callout → one button: callout first, then DML in a separate Apex transaction only on success; Apex retry up to N times; set a custom timeout (max 120 s) (p-22, p-23).
- Record-triggered flow publishes a platform event per new product; ERP CometD client misses events on connection loss → client stores last Replay ID and resubscribes from it to recover events within the 72 h window (p-24, p-25).
- ERP custom process calls a new Apex web service to create performance reviews; worried about errors and duplicates → add retry in the ERP process; make the service tolerate retries; idempotent design with a unique ERP ID stored on the SF record; check for existence before create (p-26, p-27).

## 5. Overlap
- **error-handling-for-integration-options (E)**: high — recovery rows are nearly identical (Replay ID, OM 24 h / 7 days, ETL restart, idempotent retry).
- **error-handling-escalation-and-recovery-for-failed-integration (E)**: high, same recovery rules.
- **build-scalable-integration-solution / identify-performance-needs (C)**: timeouts, concurrent long-running limit, batch windows, data contention.
- **identify-tradeoffs-limitations-and-constraints (B)**: governor limits and timeouts.
- **api-provider-and-consumer-design-considerations (C)**: idempotency and upsert by external ID likely covered.

## 6. Verdict
`merge into error-handling-for-integration-options` — resilience here means retry, replay, idempotency and state keys, which is the recovery half of error handling; one skill should own "what happens when the other side fails".

## Outdated / verify
- `getUpdated()` (SOAP) as the middleware's change-capture mechanism (p-13) is dated; CDC via Pub/Sub API is the current choice.
- CometD as the only replay client (p-08, p-25): Pub/Sub API is now recommended for external subscribers.
- Scenario 2 note for the skill: Apex can't make a callout after uncommitted DML in the same transaction, so "callout before DML" is also forced by the platform, not only best practice.
