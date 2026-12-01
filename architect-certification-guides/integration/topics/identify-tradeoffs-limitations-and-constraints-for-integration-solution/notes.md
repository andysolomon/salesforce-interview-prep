# identify-tradeoffs-limitations-and-constraints-for-integration-solution

Source: `slides.pdf` in this folder, read via OCR, 20 pages. OCR clean.

## 1. Decision

- "The proposed integration hits a limit or constraint. What alternative design works, and what do we give up?"
- "Check this integration design against Salesforce governor limits and team/standards constraints before building it."

## 2. Decision rules

### Definitions (p-04, p-05, p-06, p-07)

| Term | Meaning | Example |
|---|---|---|
| Trade-off | Giving up one aspect of a design to gain another; usually caused by a limitation; weigh pros and cons of each outcome | Shorten the remote process to fit the callout timeout (p-06) |
| Limitation | Governor limits, or a component lacking a needed capability/standard | Remote system incompatible with Apex SOAP callout standards → use Apex HTTP callout (p-07) |
| Constraint | Lack of resources/skills etc. that forces an alternative | No developers → declarative solution (p-04) |

### Limits cited

| Limit | Value | Page |
|---|---|---|
| Apex HTTP callout timeout | configurable, max 120 seconds | p-06 |
| REST/SOAP API calls | 24-hour rolling org limit (no number given) | p-06 |
| HTTP callouts per transaction (sync or async) | 100 | p-07 |
| HTTP response size, synchronous Apex | 6 MB | p-12 |
| HTTP response size, asynchronous Apex | 12 MB | p-13 |
| Platform event message published size | 1 MB max | p-13 |
| Records per create/update in one synchronous REST API call | 200 | p-14 |
| External objects (Salesforce Connect) | no record-level security; visibility only at profile/object level | p-16 |

### Limit → workaround table

| Hit this | Alternative | Cost of the trade-off | Page |
|---|---|---|---|
| Callout would exceed 120 s timeout | Reduce the work the remote process does per call | Remote redesign | p-06 |
| Daily API limit would be exceeded | Show an error and block further requests at the limit, or defer the request | UX vs completeness | p-06 |
| Remote not compatible with SOAP callout standards | Apex HTTP callout | Hand-built request/response | p-07 |
| Sync callout response > 6 MB | Make the callout async (12 MB) and push the result to the LWC with a platform event | Near-real-time instead of real-time; event message capped at 1 MB | p-12, p-13 |
| > 200 records per REST call (e.g. 2,000+ daily) | Bulk API 2.0 | Processing is asynchronous; caller must poll/adapt workflow | p-14, p-15 |
| Salesforce Connect can't restrict external records per user | Sync Apex REST/SOAP callout behind an LWC granted only to specific users | Needs code; but access is limited | p-16, p-17 |
| No developers to build/test an Apex trigger | Declarative flows + outbound message | Declarative limits | p-18, p-19 |

## 3. Questions to ask first

1. Expected payload size per callout/response, and records per call/run?
2. Expected remote processing time per request?
3. Daily API call volume vs org's 24-hour allocation?
4. Number of callouts per transaction?
5. Must the user see the result in real time, or is near real time acceptable?
6. Security granularity needed on external data (per user/record vs per profile)?
7. Team skills and capacity: declarative only, Apex available, remote-side developers available?
8. Protocols/standards the remote system actually supports?

## 4. Eval scenarios

- LWC fetches one employee from ERP, but ERP only returns all employees as JSON and that exceeds 6 MB sync limit → async Apex callout (12 MB) + platform event to deliver the one employee's data to the LWC; mind the 1 MB event limit (p-12, p-13).
- Support system pushes new/updated cases nightly via sync REST API, 200 records per call, volume may exceed 2,000 → Bulk API 2.0; accept async processing (p-14, p-15).
- View-only access to WFM performance reviews for specific users across shared profiles; Salesforce Connect proposed → sync Apex REST/SOAP callout in an LWC exposed only to those users, because external objects lack record-level security (p-16, p-17).
- Order create/update/delete must reach SOAP-capable BI system; no developers for an Apex trigger → two flows (create/update and delete) each sending an outbound message (p-18, p-19). **Caution:** outbound messages only fire on insert/update (define-components p-24 says so); a delete-triggered flow cannot send an outbound message. Treat the deck's delete half as wrong; a platform event or CDC would be the real answer for deletes.

## 5. Overlap

- **build-scalable-integration-solution** and **identify-performance-needs-and-integration-solutions** (batch C): high on the limits table (Bulk API, payload sizes, API limits).
- **evaluate-system-and-process-constraints** and **analyze-system-landscape-constraints-and-pain-points** (batch A): medium on the "constraint" half (skills, resources).
- **identify-integration-pattern** / **choosing-outbound-call-option** (batch B): medium; every workaround is a switch between options those topics list.
- **evaluate-authentication-and-authorization-needs** (batch D): low; Salesforce Connect record-level security case.

## 6. Verdict

**reference only (loaded by arc-sf-integration-pattern and the batch C scale/performance skill)** — no standalone agent action; it is a limits-and-workarounds table the pattern decision must check against.

Outdated/questionable: 6 MB / 12 MB is the Apex heap limit that also bounds callout response size (correct as cited); the delete-triggered outbound message in Solution 4 is not supported; "200 records per call" is the sObject Collections cap, not a REST API-wide rule.
