# inventory-systems-and-integration-patterns

Source: 27 pages (p-01..p-27). OCR mostly clean; diagrams p-19, p-22, p-25 are simple flow pictures whose content the text already carries.

## 1. Decision
- "Given this landscape (diagram or description), list every system and label each flow with its direction, mechanism and integration pattern."
- "Is this landscape cloud-to-ground, ground-to-cloud or cloud-to-cloud, and what capabilities does that imply?"

## 2. Decision rules

Landscape types (p-04..p-12):

| Type | Data originates | Typical capabilities | Page |
|---|---|---|---|
| Cloud-to-ground | Salesforce → on-premise | Salesforce → DMZ endpoint (firewall, services gateway, reverse proxy) → ESB (transform, mediate, orchestrate) → SOA web services; Salesforce reading on-prem DB / EDW / ODS in (near) real time | p-07, p-08 |
| Ground-to-cloud | On-premise → Salesforce | Centralised ESB handles real-time calls into Salesforce (preferred over each app calling directly); ETL with Bulk API for batch volumes; replicate Salesforce data on-prem for restore, processing diffs not whole tables; EDW → Salesforce via ETL | p-09, p-10 |
| Cloud-to-cloud | Org ↔ org / cloud ↔ cloud | Salesforce to Salesforce or REST web services between orgs; middleware for point-to-point (avoid Apex); cloud iPaaS; cloud service bus for mediation, routing, errors; or broker everything through the enterprise ESB (costly if highly resilient) | p-11, p-12 |

Pattern labelling rules (p-13, p-14, solutions):

| Observed mechanism | Pattern | Page |
|---|---|---|
| Salesforce calls remote and uses the response (e.g. flow → External Services action that stores the returned transaction ID) | RPI - Request & Reply | p-20 |
| Salesforce sends and does not wait (async Apex SOAP callout via ESB to EDW) | RPI - Fire & Forget | p-20 |
| ETL tool loads records end-of-day | Batch Data Synchronization | p-23 |
| Remote system calls Salesforce REST/SOAP API or Apex REST/web service | Remote Call-In | p-23 |
| Remote publishes platform event (via REST API), LWC subscribed and displays | UI Update Based on Data Changes | p-26 |
| Remote records exposed as external objects via Salesforce Connect | Data Virtualization | p-26 |

Key distinguishing rule: whether Salesforce *needs the response* (Request & Reply) vs not (Fire & Forget); who initiates (Salesforce = RPI, remote = Call-In); bulk/scheduled = Batch; UI push = UI Update; no copy of data = Virtualization.

## 3. Questions to ask first
- List of systems, where each runs (cloud, on-prem, other Salesforce org), and system of record per entity.
- For each flow: initiator, direction, trigger (user action, record change, schedule), mechanism (API, callout, ETL, event, Connect), sync vs async, whether the response is used.
- Middleware present (ESB, iPaaS, DMZ gateway)?
- Volume and frequency per flow.

## 4. Eval scenarios
- New Account → record-triggered flow → External Services action inserts into ERP and saves returned transaction ID; same flow sends Account to EDW via async Apex SOAP callout through ESB → (1) Salesforce→ERP = RPI Request & Reply; (2) Salesforce→EDW = RPI Fire & Forget (p-18..p-20).
- Employee__c records loaded nightly to WFM via ETL; WFM updates sent back via synchronous REST API → (1) Salesforce→WFM = Batch Data Sync; (2) WFM→Salesforce = Remote Call-In (p-21..p-23).
- ERP publishes platform events via REST on order stage changes, LWC subscribes and shows stage; ERP orders exposed via Salesforce Connect → (1) ERP→Salesforce events = UI Update Based on Data Changes; (2) ERP via Connect = Data Virtualization (p-24..p-26).

## 5. Overlap
- Batch B identify-integration-pattern-that-meets-business-requirements: same six patterns, but forward (choose) versus here backward (label); ~60%.
- evaluate-current-system-landscape (A): per-pattern mechanisms; ~30%.
- Batch B define-components-for-integration-solution: DMZ/ESB/ETL components; ~30%.

## 6. Verdict
merge into arc-sf-integration-requirements (as the "inventory current landscape" step, output = system/flow table with pattern labels) - labelling uses the same pattern definitions as batch B, so the pattern catalogue should live once (in B's skill or a shared reference) and be loaded here.

## Outdated / suspect
- Salesforce to Salesforce is legacy/retiring; recommend REST/Pub/Sub, Salesforce Connect cross-org adapter, or middleware instead.
- "OAuth or username-password authentication" for middleware (p-09): username-password OAuth flow is blocked by default in new orgs and discouraged; use JWT bearer or client credentials (hand to arc-sf-jwt-bearer / connected-app-configure).
