# evaluate-system-and-process-constraints

Source: 19 pages (p-01..p-19). OCR clean.

## 1. Decision
- "Given this use case, which system constraints (Salesforce limits, remote-system capability gaps) and process constraints (who triggers it, from which UI component, must they wait) rule options in or out?"
- "The remote system can't do X - what's the fallback integration approach?"

## 2. Decision rules

Constraint taxonomy (p-04..p-07):

| Type | Sub-type | Meaning | Deck example | Page |
|---|---|---|---|---|
| System | Salesforce | Platform/governor limits | Daily inbound API call allocation may force an alternative to per-record REST/SOAP calls | p-06 |
| System | Remote system | Missing feature or standard | No RESTful service → External Services cannot be used | p-06 |
| Process | Action | A user action in the process dictates the mechanism | User field update must send Opportunity data out → record-triggered flow with an asynchronous path | p-07 |
| Process | Component | The process mandates a UI component | User must click a quick action → quick action invokes a Lightning component or flow that makes the callout | p-07 |

Fallback table derived from the solutions:

| Constraint | Rules out | Use instead | Page |
|---|---|---|---|
| Remote has no REST service | External Services, Apex REST callouts | Apex SOAP callout (if remote supports SOAP), invoked from the LWC's Apex controller; record-triggered flow if the update itself should trigger it | p-13 |
| User must get immediate confirmation | Async/fire-and-forget | Synchronous callout from the UI component's Apex | p-12, p-13 |
| User must NOT wait | Sync callout in UI thread | Future method or Queueable from the Visualforce controller; or publish a platform event | p-15 |
| Remote cannot use CometD to subscribe to a platform event | CometD/Streaming subscription | Pub/Sub API subscription | p-15 |
| No ETL tool available | ETL-based batch load | Remote Call-In | p-17 |
| Remote cannot make SOAP calls | SOAP API Remote Call-In | REST: Apex REST service (custom Apex handles transformation) | p-17 |
| Salesforce already receives many inbound API calls daily | High-frequency per-record calls | Scheduled, batched calls to minimise API consumption | p-17 |
| Remote cannot make outbound calls (inbound only), no middleware | Remote-initiated push | Salesforce polls: scheduled Apex (SOAP/REST callout) or schedule-triggered flow (HTTP callout / External Services); run several scheduled instances at staggered times for shorter intervals | p-19 |

Facts cited: inbound API calls per day are capped per org (no number given) (p-06, p-17).

## 3. Questions to ask first
- Which side can initiate calls (outbound capable? inbound capable?) and with which protocols (REST, SOAP, CometD, Pub/Sub gRPC)?
- Is middleware or an ETL tool available?
- Does the user need the remote result before continuing (blocking) or not?
- Which UI component or automation triggers the process (LWC, Visualforce, quick action, record save, schedule)?
- Current daily inbound API consumption vs org allocation.
- Acceptable latency (could polling on a schedule satisfy it?).

## 4. Eval scenarios
- Closed Won opp must create an ERP order; rep needs an immediate response; update made in an LWC; ERP has no REST service → no External Services/REST callout; Apex SOAP callout from the LWC's Apex (if ERP supports SOAP); a record-triggered flow if the update should trigger automatically (p-12, p-13).
- New product in Salesforce must be created in SCM; user should not wait; SCM cannot use CometD; product created from a Visualforce page → publish platform event and let SCM subscribe via Pub/Sub API, or async Apex callout via future/Queueable from the page (p-14, p-15).
- Move new ERP orders into Salesforce regularly and update existing ones; no ETL tool; ERP cannot make SOAP calls; Salesforce already busy with inbound API calls → Remote Call-In via an Apex REST service with transformation logic, run on a schedule with batched records (p-16, p-17).
- WFM employee updates must update Salesforce users; WFM cannot call out but accepts inbound calls; no middleware → Salesforce polls WFM via scheduled Apex (SOAP/REST) or schedule-triggered flow; stagger multiple jobs for tighter intervals (p-18, p-19).

## 5. Overlap
- Batch B identify-tradeoffs-limitations-and-constraints-for-integration-solution: likely near-identical framing; ~60%.
- Batch B choosing-outbound-call-option-to-external-system: the fallback rows (sync vs async, flow vs Apex vs External Services) are the outbound-option decision; ~50%.
- evaluate-current-system-landscape (A): remote-system capability requirements; ~40%.
- analyze-system-landscape-constraints-and-pain-points (A): shared "constraint" definition; ~30%.

## 6. Verdict
merge into arc-sf-integration-requirements (constraint-capture step) - the taxonomy belongs in requirements capture; the fallback table should live with (or be cross-referenced from) the batch-B outbound-option/pattern skill.

## Notes
- Scenario 3's answer ("Remote Call-In using REST... done on a scheduled basis") is ambiguous about who schedules: the ERP must still initiate. Keep as written but note the ambiguity in evals.
