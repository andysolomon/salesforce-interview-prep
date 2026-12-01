# analyze-system-landscape-constraints-and-pain-points

Source: 18 pages (p-01..p-18). OCR clean; no diagrams needed.

## 1. Decision
- "An existing integration is producing bad data / leaking access / creating records it shouldn't. Which component in this landscape is the cause, and what do I check first?"
- "Audit this existing Salesforce landscape for constraints (limits that block a requirement) and pain points (components that actively cause harm)."

## 2. Decision rules

| Term | Meaning (paraphrased) | Deck example | Page |
|---|---|---|---|
| Constraint | A limit or restriction in a component that stops an integration meeting its requirement | Needing >100 synchronous callouts in one transaction hits the Apex limit of 100 callouts per transaction | p-05, p-06 |
| Pain point | A component with a defect or behaviour that harms the integration | Wrong logic in an Apex class doing a SOAP callout to ERP causes errors in the ERP | p-04, p-06 |

Salesforce features to assess when hunting pain points: org-wide defaults (OWD), profiles, permission sets, automated business processes (flows, triggers, scheduled jobs) (p-04).

Diagnostic rules drawn from the solutions:

| Symptom | Look at | Ignore | Page |
|---|---|---|---|
| Users can edit records they were never shared | OWD of the object (Public Read/Write opens everything); "Modify All" object permission on profile/permission sets | Field-level customizations | p-11 |
| Users can *see objects* they should not | Object permissions (Read) on profiles and permission sets. OWD and sharing rules govern record-level access only, not object-level access | OWD, sharing rules | p-13 |
| Invalid / incomplete field values on records | Inbound writers: AppExchange integration app and record-triggered flows that write data from ERP via External Services | Validation rules, page layouts, record types (these protect or present data, they do not write it) | p-15 |
| Records appearing in a remote system that should not exist | Only the component that *creates* records in that system (here, the async Apex that sends Closed opportunities to ERP) | Inbound Apex REST service, scheduled update job, LWC platform-event subscriber (none create orders) | p-17 |

General rule: trace the data-flow direction and the verb (create vs update vs read). Only components that write in the faulty direction with the faulty verb are suspects.

Facts cited: Apex callouts per transaction = 100 (p-06).

## 3. Questions to ask first
- What exactly is wrong: access (who can see/edit), data quality (bad values), or unexpected records (create in the wrong system)?
- Which system shows the symptom, and which components write to that system/object?
- Which external apps can change Salesforce security metadata (profiles, permission sets, sharing rules) via API?
- What OWD, profiles, permission sets apply to the affected users?
- Is the symptom record-level or object-level?

## 4. Eval scenarios
- Security-management app changes sharing; reps without record access can edit all Opportunities; all reps share a profile with Edit on Opportunity → check Opportunity OWD is not Public Read/Write, and check profile/permission sets for Modify All (p-10, p-11).
- External app edits profiles/permission sets/sharing rules via SOAP API; some sales associates can see Accounts and Contacts they should not → check object Read permission on their profiles and permission sets; OWD/sharing rules are record-level only and not the cause (p-12, p-13).
- AppExchange lead-integration app + record-triggered flows writing ERP data via External Services + validation rules + custom layouts/record types; bad values on Account and Lead → the AppExchange integration and the ERP record-triggered flow (p-14, p-15).
- Async Apex sends Closed opps to ERP for order creation; Apex REST receives order updates; daily scheduled Apex re-sends updated opps; LWC listens to platform event; phantom orders in ERP → inspect the async Apex order-creation logic only (p-16, p-17).

## 5. Overlap
- evaluate-system-and-process-constraints (batch A): same "constraint" idea, forward-looking (designing new) versus this deck's backward-looking audit. ~40%.
- evaluate-current-system-landscape (A): shares the governor-limit-as-constraint framing. ~20%.
- Batch E error-handling topics: diagnosing a failing integration overlaps with error handling/recovery. ~20%.
- Batch D security topics: scenarios 1-2 are pure sharing-model diagnosis (OWD, profiles, Modify All), which D's authorization topics cover. ~30%.

## 6. Verdict
merge into arc-sf-integration-requirements (as an "audit existing landscape" step) - the diagnostic rules are short and only useful alongside the landscape inventory; the sharing-model checks are generic Salesforce knowledge that arc-salesforce-engineering can act on.
