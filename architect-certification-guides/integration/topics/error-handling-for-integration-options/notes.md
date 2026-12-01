# Error handling for integration options

Source: `slides.pdf` in this folder, read via OCR (75 pages, OCR mostly clean; p-07 is a flow diagram with no extra content). The deepest deck in batch E: per pattern, per Salesforce tool, how errors surface and how to handle them, plus a middleware capability section and 4 scenarios.

## 1. Decision

- "Which system should handle errors for this integration, and how, given the tool we use (External Services, LWC/Apex callout, Outbound Message, Platform Event, CDC, Bulk/REST/SOAP API, Streaming API, Salesforce Connect)?"
- "Write the error handling for this callout / subscriber / bulk job / flow."
- "Why is this integration failing (gap events, 403 handshake, rate limit, INVALID_SESSION_ID) and what should the client do?"

## 2. Decision rules

### Owner of error handling, by tool (p-05)

| Tool | Owner |
|---|---|
| External Services (via Flow) | Caller (Salesforce flow) |
| SOAP / REST / Bulk API | Whatever app starts the call |
| Outbound Messaging | Remote system |
| Platform Events | Remote system (subscriber) |
| Change Data Capture | Remote system (subscriber) |
| Streaming API | Subscribing client, using error codes on the channel |
| Salesforce Connect | Caller (Salesforce) |

### Request & Reply (caller handles, commit only on success) (p-07, p-08)

| Tool | Mechanism | Page |
|---|---|---|
| External Services + Flow | Read the status code from the response schema; Decision element branches success vs. error screen | p-09 |
| | Add a Fault Path on the action for unexpected errors | p-10 |
| | An unhandled flow error emails details and a link to the failed interview | p-10 |
| Apex behind LWC/Aura | try/catch around risky code; several catch blocks for specific exception types; rethrow as `AuraHandledException` for a friendly message | p-11 |
| | `CalloutException` on callout failure; `AsyncException` when e.g. a job fails to enqueue | p-12 |
| Aura client | Callback response state; `AuraHandledException` sets state to ERROR | p-13 |
| LWC `@wire` | Check `error` property; wrap processing of `data` in client-side try/catch for unexpected shapes | p-14 |
| LWC imperative | Promise `.catch()` or async/await inside try/catch | p-15 |
| Visualforce | try/catch in controller; `ApexPages.addMessage()` + `<apex:pageMessages>`; Continuation callback carries state, continuation-specific errors use status codes >= 2000 | p-16 |
| Apex trigger | Callouts only async via `@future`; try/catch inside the future method; result can't return to the original transaction; usual reporting is an email | p-17 |
| Batch Apex | `Database.AllowsCallouts`; unhandled error sends an email; `Database.RaisesPlatformEvents` fires a platform event (BatchApexErrorEvent) on unhandled error | p-18 |
| | Catch and store error + Job Id in a custom object, email alert on insert; monitor via SOQL on `AsyncApexJob` or Setup > Apex Jobs | p-19 |

### Fire & Forget (p-21 to p-24)

| Tool | Error handling | Recovery | Facts |
|---|---|---|---|
| Platform Events | Entirely in remote system; published events can't be rolled back with the transaction | Replay ID | Messages kept 72 hours; past events retrievable via CometD (p-22) |
| Outbound Messaging | Remote system | Auto-retry if no positive ack within the timeout | Timeout 20 s; retries for 24 h; interval grows exponentially from 15 s to 60 min; support can extend to 7 days; failed messages sit in a queue for manual retry (p-23) |
| Async Apex callout | Caller only for the initial invocation (e.g. timeout with no ack); remote system after that | Custom retry, e.g. a Retry button in an LWC | p-24 |

### Batch Data Synchronization — depends on where it fails (p-26)

| Failure location | Handling | Recovery | Page |
|---|---|---|---|
| Reading via CDC | Remote subscriber owns queueing/processing/errors; CDC events can't be rolled back | Replay ID; 72 h retention; CometD retrieves past events | p-27 |
| CDC gap event | Sent when an event exceeds 1 MB, a field type is being converted, an internal error occurs, or an unrelated DB operation runs (e.g. archiving Activities) | Gap event carries record IDs; re-fetch records, e.g. SOAP `retrieve()` | p-28 |
| Reading via 3rd-party ETL | Retry; on repeated failure: log, retry, terminate, notify | Restart ETL; failed records: immediate restart, or delayed restart so data can be fixed | p-29, p-30 |
| Writing to Salesforce | API returns record identifiers, success/failure flag, error list per failed record → retry from these | Same restart rules | p-31, p-32 |
| External master system | Remote system's own practices | — | p-33 |

### Remote Call-In — remote system handles (p-35 to p-42)

Options: SOAP API, REST API, Apex SOAP web services, Apex REST services (several updates in one transaction), Bulk API 2.0 for more than 2,000 records (p-35).

| Rule | Page |
|---|---|
| Caller implements timeout + retry when Salesforce doesn't answer | p-36 |
| Middleware can bridge and hold error/recovery logic | p-36 |
| Remote can publish platform events through SOAP/REST/Bulk; replay IDs let Salesforce re-fetch within retention | p-37 |
| Caller must be idempotent to avoid duplicate inserts / redundant updates | p-37 |
| SOAP fault returns an `ExceptionCode` (malformed message, failed auth); per-record `Error` has statusCode, message, fields, extendedErrorDetails | p-38 |
| SOAP `login()` session expires after 120 min by default → `INVALID_SESSION_ID`; recover by logging in again. SOAP API login retires Summer '27; use External Client Apps + OAuth (Client Credentials or Web Server flow) | p-39 |
| REST: HTTP status in header; body has code, message, field/object | p-40 |
| Bulk API error codes: ExceededQuota, InvalidBatch, InvalidJob, InvalidSessionId, Timeout, Unknown | p-41 |
| Bulk results (XML/JSON/CSV) via GET; Success/Error columns identify failed rows → fix and resubmit in a new batch; on batch timeout split into smaller batches | p-42 |

### UI update based on data changes — Streaming API (p-44 to p-49)

Streaming API has built-in retry; the subscriber (LWC/VF) handles returned errors (p-44).

| Error | Condition | Client action | Page |
|---|---|---|---|
| 401 Authentication invalid | on `/meta/connect`, advice `reconnect=none` (token/session revoked) | Re-authenticate and reconnect | p-45 |
| 403 Handshake denied with nested 401 | on `/meta/handshake` | New handshake | p-46 |
| 403 Unknown client | network drop, server deleted client state; advice `reconnect: handshake` | Handshake, then resubscribe | p-47 |
| 403 Handshake denied, reason in `ext` | failed validation: API version, max concurrent clients, simultaneous connections | Fix API version / reduce clients | p-48 |
| 503 Server too busy | temporary | Retry after a few minutes | p-49 |

### Data Virtualization — caller (Salesforce) handles (p-51 to p-57)

| Rule | Page |
|---|---|
| Salesforce Connect Validator (AppExchange) tests duplicate IDs, sort, filter, create, delete and reports failure causes | p-52 |
| Apex writes to external objects use `insertAsync()/updateAsync()/deleteAsync()` with callbacks; status in `BackgroundOperation` via API/SOQL | p-53 |
| Rate-limit errors: enable High Data Volume on the external data source, run fewer SOQL/SOSL, cache rarely changing data in Apex, ask support for a higher limit | p-54 |
| Mixed DML when a record-triggered flow writes an external object after a standard record update → put it in a separate transaction (async path) | p-55 |
| Custom alternative: sync Apex SOAP/REST callout from VF/LWC = Request & Reply rules | p-56, p-57 |
| Custom and cross-org adapters have callout limits; OData, DynamoDB, GraphQL adapters do not (per deck) | p-73 |

### Middleware capabilities (p-59 to p-64)
Event handling/routing, protocol conversion, translate/transform, queue and buffer when target is down, sync/async transport, routing, choreography vs. orchestration, ACID transactionality, ETL, long polling. Rules the deck states: don't do heavy transformation or routing in Apex (maintenance, performance) (p-61, p-62); complex orchestration and multi-system transactions belong in middleware because of Salesforce timeouts and governor limits and because Salesforce can't join external transactions (p-63).

## 3. Questions to ask first
1. Pattern and tool in use (table above)?
2. Sync or async; is a user waiting?
3. Where can it fail: initial invocation, remote processing, read, write, delivery?
4. Retention/replay need: how long can the subscriber be down? (72 h ceiling)
5. Volume: Bulk API vs. REST/SOAP; adapter type for Salesforce Connect.
6. Is there middleware to own retries, queueing and transformation?
7. Does the caller have an idempotency key / external ID?
8. Auth method (SOAP login vs. OAuth) — affects session-expiry handling.

## 4. Eval scenarios
- Partner org syncs accounts via CDC over CometD; sometimes a gap event arrives instead of a change event → gap event carries record IDs; consumer re-fetches those records from Salesforce (p-66, p-67).
- External Services flow for pension scheme; remote system sometimes doesn't answer, causing unhandled flow errors → keep status-code branching, add a Fault Path on the action that emails or shows an error screen (p-68, p-69).
- Vehicle test results pushed via Streaming API to a subscribed Lightning component; notifications missing; logs show `403::Handshake denied` → read `failureReason`; e.g. simultaneous-connection limit exceeded → reduce subscribed clients or retry later (p-70, p-71).
- Reseller uses Salesforce Connect from a VF page; rate-limit errors at peak; data volume is low → cache seldom-changing data in Apex to cut callouts (don't cut SOQL/SOSL, which hurts productivity); then ask support for higher limit (p-72, p-73).

## 5. Overlap
- **error-handling-escalation-and-recovery-for-failed-integration (E)**: fully contained in this deck.
- **build-resilience-for-system-updates (E)**: high — same recovery content (Replay ID, OM retries, ETL restarts, idempotency) framed as resilience; adds state keys, timeouts, batch windows.
- **choosing-outbound-call-option-to-external-system (B)**: the tool list for Request & Reply / Fire & Forget overlaps; B picks the tool, this handles its failures.
- **identify-integration-pattern-that-meets-business-requirements / define-components (B)**: middleware capability section likely duplicated there.
- **identify-tradeoffs-limitations-and-constraints (B)**, **build-scalable-integration-solution (C)**: Salesforce Connect rate limits, Bulk batch splitting.
- **evaluate-authentication-and-authorization-needs (D)**: SOAP login retirement and OAuth flows (p-39).

## 6. Verdict
`standalone skill` — the agent writes real code from it (Fault Paths, AuraHandledException, gap-event handling, Bulk retry, CometD/Streaming reconnect); absorb the escalation deck and the resilience deck into it.

## Outdated / verify
- Streaming API PushTopic/generic streaming and CometD are legacy; Pub/Sub API is the current recommended subscriber API for platform events and CDC, and LWC uses `lightning/empApi`. The deck never mentions Pub/Sub API.
- Process Builder and workflow rules (named as publishers / outbound-message senders, p-21) are retired; use Flow.
- Outbound Messaging timeout "20 seconds" (p-23): verify against current docs.
- "No callout limits for OData adapters" (p-73): older docs listed per-hour OData callout limits; verify.
- Bulk API 1.0 batch concepts (InvalidBatch, split batches) don't apply to Bulk API 2.0, which manages batches itself; the deck mixes them.
