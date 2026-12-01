# Error handling, escalation and recovery for a failed integration

Source: `slides.pdf` in this folder, read via OCR (22 pages, OCR clean). Short deck: one page per pattern plus a 4-requirement scenario (Cosmic Bakery).

## 1. Decision

- "This integration uses pattern X. Which system owns error handling, how are failures escalated, and how does it recover?"
- "Add error handling / retry / recovery to this integration design."

The core rule: the owner of error handling follows from the integration pattern and from where the work is at the moment it fails (p-04).

## 2. Decision rules

### Who handles errors, by pattern

| Pattern | Who handles errors | Escalation | Recovery | Page |
|---|---|---|---|---|
| Remote Process Invocation, Request & Reply (synchronous Apex callout from LWC/VF) | The caller (Salesforce) | Show the error to the user on the page and/or write it to a log table (custom object) | Commit nothing in Salesforce until the reply says success; the caller retries | p-05, p-06 |
| RPI, Fire & Forget: async Apex REST/SOAP callout | Caller for the first invocation only; remote system after handoff | (not stated) | Remote system may build a custom retry | p-05, p-07 |
| RPI, Fire & Forget: Outbound Messaging | Remote system | — | Salesforce retries automatically when no positive ack arrives in the timeout, for up to 24 hours | p-07 |
| RPI, Fire & Forget: Platform Events | Remote system (subscriber) | — | Subscriber replays using the Replay ID | p-07 |
| Batch Data Sync: Change Data Capture | Remote system: queueing, processing, error handling | — | Subscriber retries via Replay ID | p-08 |
| Batch Data Sync: ETL read | ETL / remote | On repeated failure: log to control/error tables, retry, terminate if still failing, notify | Retry only non-infrastructure errors | p-08 |
| Batch Data Sync: ETL write | ETL / remote | Per-record success/failure plus error collection from the API | Retry using record identifiers; immediate restart or next scheduled run for failed records; delayed restart when data needs triage | p-08 |
| Remote Call-In (external system calls Salesforce API) | Remote system, incl. timeouts and retries; middleware may hold the logic | — | Custom retry only if QoS requires it, and it must be idempotent | p-05, p-09 |
| Data Virtualization (Salesforce Connect) | Caller (Salesforce) | — | Salesforce Connect Validator (AppExchange) runs common queries and reports error types and causes | p-05, p-10 |

### General rules
- A custom retry mechanism is warranted when the quality-of-service requirement demands it (p-04, p-09).
- Any retry from a remote caller into Salesforce must be idempotent (p-05, p-09, p-22).
- For Remote Call-In the remote side should also run a reliable messaging system to absorb errors and timeouts (p-22).

### Facts cited
- Outbound Messaging retries for up to 24 hours when no positive acknowledgement is received (p-07).
- Platform events and CDC events are replayable by Replay ID (p-07, p-08, p-20). (Retention window not given in this deck; see error-handling-for-integration-options p-22/p-27: 72 hours.)

## 3. Questions to ask first
1. Which integration pattern is this (who initiates, sync or async)?
2. Which Salesforce mechanism carries it (sync Apex callout, async callout, Outbound Message, Platform Event, CDC, ETL, inbound REST/SOAP, Salesforce Connect)?
3. Is a user waiting on the result (decides UI error display vs. log)?
4. What is the QoS requirement — must every message arrive, how fast? (decides whether to build custom retry)
5. Is there middleware that can own retry and error logic?
6. Can the receiving side detect duplicates (idempotency key, external ID)?
7. Who should be told when it fails, and through what (log object, email, dashboard)?

## 4. Eval scenarios
- LWC + synchronous Apex REST callout sends a Closed Won opportunity to ERP to create an order; on success update an opportunity field → Request & Reply: LWC shows the error and it is also logged to a custom object for escalation; Apex controller retries; update the opportunity only after a success response (p-15, p-16).
- Record-triggered flow on case close fires an async Apex SOAP callout to a reporting system → Apex handles exceptions on the initial call only; the remote system owns errors after handoff and may build its own retry (p-17, p-18).
- CDC to keep ERP accounts in sync → ERP owns queueing, processing, logging and retries; it replays from the last processed event using Replay ID (p-19, p-20).
- Homegrown payroll pushes compensation into Salesforce via REST API → Remote Call-In: payroll system owns errors, timeouts and retries; middleware may hold the logic; custom retry must be idempotent; remote side needs reliable messaging (p-21, p-22).

## 5. Overlap
- **error-handling-for-integration-options (E)**: near-total. That deck repeats every row of the table above with much more detail (per-tool mechanisms, error codes, limits). This deck adds only the escalation wording (log table, notify) and the Cosmic Bakery scenarios.
- **build-resilience-for-system-updates (E)**: high. Same per-pattern recovery rules (commit after success, Replay ID, ETL restart, idempotent retry).
- **identify-integration-pattern-that-meets-business-requirements (B)**: the pattern taxonomy itself; this deck assumes the pattern is already chosen.
- **identify-tradeoffs-limitations-and-constraints-for-integration-solution (B)**: likely touches retry/QoS limits.

## 6. Verdict
`merge into error-handling-for-integration-options` — it is a strict subset of that deck; keep its four scenarios as evals of the merged skill.
