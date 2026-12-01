# determine-standards-components-techniques-and-security-mechanisms

Source: `slides.pdf` in this folder, read via OCR, 39 pages. OCR clean. About 15 of the 39 pages (p-14 to p-27) cover Commerce Cloud (B2C) strategy and network-security background rather than core-platform integration.

## 1. Decision

- "Given this integration, what standards must each side support (WSDL/SOAP versions, HTTP verbs, CometD, OData), and which calling mechanism should trigger it in Salesforce (UI, DML event, batch, inbound simple/complex/bulk)?"
- "What security mechanism does each component need (OAuth trust, session reuse, one-way vs two-way TLS, IP allowlisting, event permissions, signing)?"

## 2. Decision rules

### Standards the remote side must support

| Component | Standard / requirement (page) |
|---|---|
| Apex SOAP callout | WSDL 1.1, SOAP 1.1, WS-I Basic Profile 1.1, HTTP (p-04, p-06) |
| Apex HTTP callout | GET, POST, PUT, PATCH, DELETE (p-05, p-06) |
| Outbound messaging | Remote side runs a listener for a Salesforce-supplied WSDL (contract-first, Salesforce owns the contract) (p-06) |
| Platform events (external subscriber) | CometD client: custom, or EMP Connector (p-07) |
| SOAP API (inbound) | Contract-first client built from Enterprise or Partner WSDL stubs (p-07) |
| REST API (inbound) | Client authenticates with OAuth 2.0 or username/password (p-07) |
| Apex web service (inbound) | Remote side consumes the generated class WSDL; methods use the `webservice` keyword (p-08) |
| Apex REST service (inbound) | URIs and verbs defined with `@RestResource`, `@HttpGet`, `@HttpPost`, etc. (p-08) |
| Salesforce Connect | Remote exposes OData 2.0 or 4.0; another Salesforce org uses the cross-org adapter over the REST API; otherwise write a custom adapter with the Apex Connector Framework (p-08) |

### Calling mechanism by trigger

| Trigger | Mechanism (page) |
|---|---|
| A user clicks something in the UI | Enhanced External Service from Flow, Lightning component, or Visualforce (p-04, p-09) |
| A record changes (DML) | Flow or Apex trigger (p-09) |
| Batch processing against a remote system | Batch Apex (p-09) |
| Remote system does a simple read/create | REST or SOAP API (p-10) |
| Remote system needs a complex multi-step operation | Custom Apex SOAP web service, Apex REST service, or a Flow invoked over REST (p-10) |
| Remote system moves large volumes (millions) | Bulk API 2.0 (p-10) |

### Security mechanism by component

| Component | Mechanism (page) |
|---|---|
| Apex HTTP/SOAP callout | One-way TLS by default; two-way (mutual) TLS with a self-signed or CA-signed cert; WS-Security is not supported in WSDL2Apex-generated proxies; integrity via one-way hashes or signatures with the Apex `Crypto` class; remote behind a firewall (p-11). Client cert attached with `HttpRequest.setClientCertificateName()` (p-36). |
| Outbound messaging | One-way TLS by default; two-way with the outbound-messaging certificate; allowlist Salesforce IP ranges; firewall (p-11) |
| Platform events | Publisher needs Create on the event; subscriber needs Read; external subscribers must authenticate to the Streaming API (p-12) |
| REST API | OAuth trust before calls; session ID also obtainable via SOAP login or an outbound message; cache and reuse the session/token for performance (p-12) |
| SOAP API | Log in for a session ID first (or take one from an outbound message); cache and reuse (p-13) |
| Apex web/REST service, Bulk API 2.0 | OAuth trust required (p-13) |

### Integration strategies and principles (B2C Commerce framing, p-20 to p-23)

| Choice | Rule |
|---|---|
| Sync vs async | Sync for stateless real-time lookups (tax, loyalty, order history); send the whole payload in one request (e.g. the full basket) rather than holding state across several. Async for scheduled jobs, file transfers, off-peak (p-20). |
| Push vs pull | Push: the source starts it (CRM sends changes; Change Data Capture). Pull: the target asks (SFTP fetch; Apex callout for weather) (p-21). |
| Client-side vs server-side | Client-side (browser/Ajax) for widgets (ratings, captcha, maps); server-side when a secret/credential is needed or data must persist or be indexed (p-22). |
| Loose coupling | Publishers do not know their subscribers (platform events) (p-23). |
| Transfer server | Decoupled file exchange (SFTP/HTTP) with PCI/PII and encryption considered (p-23). |

Security layers (p-25 to p-27): transport layer (dedicated firewall link, mutual certificates, HTTPS) and application layer (encrypted payloads, signed SOAP, Basic auth or expiring OAuth bearer tokens). Protocols listed: HTTPS, SFTP, Basic Auth, OAuth, TLS, SOAP message signing.

## 3. Questions to ask first

- What can the remote system technically do: REST only, SOAP, CometD, OData, SFTP?
- What triggers the integration in Salesforce: a user action, a record change, a schedule?
- Inbound: simple single-object operation, a multi-step business transaction, or bulk?
- Does the remote endpoint require mutual TLS, IP allowlisting, or message signing?
- How will the remote client get and refresh its token (OAuth flow; reuse the session)?
- Does the payload carry PCI/PII?

## 4. Eval scenarios

- FMS can make HTTP requests but not SOAP; create a `Shipment__c` record when a shipment is made → REST API POST to `/services/data/vXX.X/sobjects/Shipment__c/` with `Authorization: Bearer <token>` and `Content-Type: application/json`, JSON body; auth via OAuth 2.0 (p-31, p-32).
- TPS (SOAP-capable) must create an order, a log record and an email in Salesforce for each new order → custom Apex SOAP web service doing all three steps; TPS builds stubs from the class WSDL (Setup > Apex Classes); OAuth trust required; the deck notes SOAP `login()` retires in Summer '27 (p-33, p-34).
- New account with a full shipping address must go to FMS for route planning → record-triggered flow, asynchronous path, HTTP POST after commit; one-way TLS by default, add a self-signed or CA cert for mutual TLS via `setClientCertificateName` (p-35, p-36).
- Load last year's transactions into a custom big object → Bulk API 2.0 with an OAuth access token: POST to create the job, PUT the data, PATCH to close it, then check status via the job endpoint or Setup > Bulk Data Load Jobs (p-37, p-38).

## 5. Overlap

- **api-provider-and-consumer-design-considerations (C):** high (same API catalog and session/OAuth rules).
- **specify-salesforce-apis-for-proposed-integration-solution (B):** high (the inbound simple/complex/bulk rule).
- **choosing-outbound-call-option-to-external-system (B):** high (the calling-mechanism table).
- **define-components-for-integration-solution (B):** medium-high ("components").
- **security-solution-for-inbound-and-outbound-integrations (D):** high for the security-mechanism table (mutual TLS, IP allowlisting, OAuth trust).
- **identify-integration-pattern (B):** medium (sync/async, push/pull).

## 6. Verdict

**Split and merge.** Standards and calling mechanisms go into the API-selection skill, together with api-provider and B's specify-apis and choosing-outbound. The security-mechanism table goes into D's inbound/outbound security skill. **Drop** the Commerce Cloud product pages (p-14 to p-18) and the OSI model page (p-25) as exam-only. Reason: no part of this deck is its own decision; each part restates a decision another topic owns.

Outdated in the deck:
- CometD/EMP Connector is presented as the way to subscribe to events. Pub/Sub API (gRPC) is now the recommended route, and EMP Connector is no longer maintained.
- Username/password for the REST API is presented as an option. That OAuth flow is now discouraged and blocked by default in new orgs.
- SOAP `login()` retirement (Summer '27) is noted on p-34.
- The REST example pins API v60.0.
