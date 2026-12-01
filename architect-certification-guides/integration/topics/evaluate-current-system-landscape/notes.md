# evaluate-current-system-landscape

Source: 23 pages (p-01..p-23). OCR clean.

## 1. Decision
- "For each integration pattern we might use, what must the remote system support (standards, protocols), and what Salesforce boundaries and limits apply?"
- "Can system X take part in pattern Y? What does it need?"

## 2. Decision rules

Four lenses (p-05):

| Lens | Meaning | Example |
|---|---|---|
| Standards | Remote system must comply with a spec | Streaming API UI needs a JS Bayeux client (CometD) |
| Protocols | Mechanism the remote end must implement | Outbound Messaging needs a SOAP listener on the remote side |
| Boundaries | Scope a transaction or call can cover | SOAP API: one transaction cannot span multiple API calls |
| Limitations | Governor limits | Max 100 callouts per Apex transaction |

Per-pattern requirements and limits:

| Pattern | Remote system must... | Salesforce limits / caveats | Page |
|---|---|---|---|
| RPI Request & Reply (sync) | Apex SOAP: support WSDL 1.1, SOAP 1.1, WS-I Basic Profile 1.1, HTTP. Apex HTTP: accept HTTP, reachable over public Internet. Middleware (if any): support synchronous transport. External Services: be a RESTful service (OpenAPI) | 100 callouts per transaction; 120 s cumulative callout timeout per transaction | p-04, p-06 |
| RPI Fire & Forget (async) | Async Apex REST/SOAP: same standards as sync. Outbound Messaging: implement a listener for Salesforce's predefined SOAP message; contract-first, Salesforce supplies the WSDL | Deck: only 1 job may be enqueued with System.enqueueJob (true only from an already-async context; sync limit is 50 - deck is imprecise) | p-07 |
| Batch Data Sync | CDC: remote side needs an integration app to receive events and apply updates. Third-party ETL replication: uses SOAP API or Bulk API | HTTPS for calls to Salesforce API; middleware with ETL must support asynchronous transport | p-08 |
| Remote Call-In | Must be able to implement a client for REST/SOAP API or Apex REST/SOAP web service | SOAP API: a transaction cannot span calls, but one call can touch multiple objects. REST composite resources batch a series of updates in one call. Deck: 200 records per API call; use Bulk API 2.0 above 2,000 records | p-09 |
| UI Update on Data Changes | UI must use a JS Bayeux client (CometD); HTTPS recommended | Delivery and order of notifications not guaranteed; no notifications from Bulk API changes | p-10 |
| Data Virtualization | Salesforce Connect: external system must support an adapter (OData 2.0, OData 4.0/4.01, cross-org; custom adapter via Apex Connector Framework not mentioned). Request & Reply alternative: accept web service/HTTP calls | No callout limits imposed on OData adapters; but respect the external source's own limits | p-11, p-22 |

Solution-level rules:
- Inbound order data needing parsing before record creation → Apex REST/web service, at the cost of remote client support plus Apex to maintain (p-16).
- LWC showing remote data live via Apex HTTP callout → remote must be publicly reachable over HTTP; 100 callouts per transaction from that LWC request (p-18).
- LWC notification of remote events → empApi (CometD under the hood); no delivery/order guarantee (p-20).
- External objects in list views, detail pages, reports, flows → Salesforce Connect with OData; real-time callouts, no Salesforce callout limit (p-22).

## 3. Questions to ask first
- Which protocols/specs does each remote system expose (REST + OpenAPI, SOAP + WSDL version, OData version, CDC/Pub/Sub client capability)?
- Is the remote endpoint reachable from the public Internet (or only via middleware/private connectivity)?
- Can the remote system act as a client (call in) and/or a server (receive calls)?
- Is there middleware, and does it support sync or only async transport?
- Expected per-transaction call counts and response times (vs 100 callouts / 120 s).
- Record volumes per call (vs 200 per call; Bulk above ~2,000).

## 4. Eval scenarios
- TPS must push web orders into Salesforce; data needs extracting before an Order is created; Remote Call-In → Apex REST or SOAP web service; TPS must be able to call it; extra Apex to maintain (p-15, p-16).
- LWC must show SCM raw-material data in real time via HTTP callouts → SCM must accept HTTP and be publicly reachable; middleware (if any) must be synchronous; ≤100 callouts per transaction (p-17, p-18).
- LWC must show a message when a new invoice is created in TPS via Streaming API → CometD/Bayeux client via empApi; delivery and order not guaranteed (p-19, p-20).
- SCM warehouse data exposed via Salesforce Connect for list views, detail pages, reports, flows → SCM must support OData 2.0/4.0/4.01; no callout limits for OData, but external source limits apply (p-21, p-22).

## 5. Overlap
- Batch B identify-integration-pattern-that-meets-business-requirements and specify-salesforce-apis: the per-pattern mechanism list is the same content Salesforce's Integration Patterns guide gives; ~60%.
- Batch B identify-tradeoffs-limitations-and-constraints: limits table overlaps heavily; ~50%.
- evaluate-system-and-process-constraints (A): same idea at system level; ~40%.
- Batch C build-scalable/performance: 200 vs Bulk API threshold; ~15%.

## 6. Verdict
reference only (loaded by the batch-B pattern skill and arc-sf-integration-requirements) - a per-pattern "what the remote side must support + limits" table is lookup data, not a decision of its own.

## Outdated / suspect
- Streaming API (PushTopic/generic) and CometD framing is legacy; Pub/Sub API (gRPC) is now the recommended external subscriber; LWC uses lightning/empApi. PushTopic and generic streaming are in maintenance.
- "200 records per API call" is the SOAP create/update / sObject Collections limit, not a general REST limit; "Bulk API 2.0 for more than 2,000 records" is a rule of thumb, not a platform limit.
- enqueueJob limit stated as 1 without the async-context qualifier.
