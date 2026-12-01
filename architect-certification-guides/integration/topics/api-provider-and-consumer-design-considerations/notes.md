# api-provider-and-consumer-design-considerations

Source: `slides.pdf` in this folder, read via OCR, 32 pages. OCR clean; p-15 diagram checked against the image.

## 1. Decision

- "An external system needs to read or write Salesforce data. Which Salesforce API should it call, and which limits and constraints must the design budget for?" (Salesforce as **provider**)
- "Salesforce needs to call an external API. Should it use External Services or a hand-written Apex REST/SOAP callout, and which governor limits and transaction rules constrain it?" (Salesforce as **consumer**)
- Secondary: "Should this go point-to-point or through MuleSoft (API-led: System / Process / Experience layers)?"

## 2. Decision rules

### Salesforce as API provider (inbound)

| API | Use when | Key constraints (page) |
|---|---|---|
| REST API | Simple CRUD/query from a remote client; JSON/HTTP | Needs a session/access token from a valid login (p-06). Composite resources bundle several operations in one call; the all-or-none option rolls back every change if one fails (p-06). Up to 200 records per create/update/delete call (p-06). Counts against the 24-hour org API request limit (p-06). |
| SOAP API | Client is contract-first and wants a WSDL | Enterprise WSDL: strongly typed, specific to one org. Partner WSDL: loosely typed, works across orgs (p-07). All-or-none available; 200 records per call; counts against the 24h limit (p-07). |
| Bulk API 2.0 | More than 2,000 records per operation; hundreds of thousands to millions; asynchronous is acceptable | REST-based, same auth as REST (p-08). Deck figures: 15,000 batches per rolling 24h, max 10,000 records per batch, 150 million records uploaded per rolling 24h (p-08, p-25). Flow: create job, upload data, close job, poll for results later (p-25). |
| Streaming API / platform events | Push notifications to clients | Delivery and ordering are not guaranteed; Bulk API changes do not generate (PushTopic) notifications; use HTTPS (p-09). Standard-volume PE: 100,000 published/hour; high-volume PE: 250,000 published/hour; max event message 1 MB (p-09). Standard-volume platform events are legacy and slated for retirement in Summer '27 (p-09). |

**Daily API request allocation (Unlimited/Enterprise):** 100,000 + (licenses x per-license calls) + purchased add-ons, per 24 hours. REST, SOAP, Bulk API and Bulk API 2.0 calls all draw from it (p-23).

### Salesforce as API consumer (outbound)

| Mechanism | Use when | Key constraints (page) |
|---|---|---|
| External Services | The external API has an OpenAPI spec and the call is made from Flow / low-code | Auth must come from a Named Credential; Flow cannot hold auth data itself (p-10, p-29). Media types: application/json, application/x-www-form-urlencoded, text/plain (p-10). Schema: OpenAPI 2.0 or 3.0, JSON, UTF-8 (p-10). Schema up to 10,000,000 characters (10 MB); max 150 External Services registrations per org (p-10, p-29). |
| Apex REST/SOAP callout | Custom logic, SOAP services, LWC-driven calls | Max 100 callouts per Apex transaction (p-11). Default timeout 10 s, configurable up to 120,000 ms; cumulative callout time per transaction max 120 s (p-11, p-31). Long-running request threshold of 5 s also applies (p-11). No callout after uncommitted DML, or with pending async Apex, scheduled Apex or email in the same transaction: do the callout first (p-11, p-27, p-31). Block callouts while the org is in read-only maintenance mode (p-11). SOAP: generate stub and type classes from the WSDL with WSDL2Apex (Setup > Apex Classes) (p-27). |

### Point-to-point vs MuleSoft

| Option | When (p-13 to p-18) |
|---|---|
| Pre-built connector | A connector exists for the target |
| Custom on standard APIs | Few systems, simple flows |
| MuleSoft Anypoint (API-led) | Many systems; reuse wanted. System APIs wrap backends (ERP, bank), Process APIs combine them (Orders, Invoice, Shipment), Experience APIs shape data per channel (mobile, web, IoT) (p-14, p-15). Design Center + mocking, Exchange as asset catalog, Management Center for operations, Mule runtime (Java ESB) (p-16, p-17). |
| MuleSoft Composer (Flow Integration) | Click-built syncs from Salesforce Flow to apps like Google Sheets, ERP quote-to-cash, case escalation, org-to-org sync (p-18) |

## 3. Questions to ask first

- Direction: who initiates, Salesforce or the other system?
- Records per operation and per day (200 / 2,000 thresholds; daily API allocation).
- Edition and license counts (to compute the daily API allocation).
- Must the operation be all-or-none?
- Does the remote side speak REST/JSON or SOAP/WSDL? Is there an OpenAPI spec?
- Synchronous user wait or background? Expected remote response time (10 s default, 120 s max)?
- Does the same transaction do DML before the call?
- Sensitivity of the data returned (encryption, who may see it).
- How many systems will share the integration (point-to-point vs API-led middleware)?

## 4. Eval scenarios

- ERP users need Salesforce product descriptions on demand; REST API proposed → authenticate for a session/token, use the Query resource with SOQL; budget the daily API allocation (Unlimited: 100,000 + licenses x per-license + add-ons), shared with SOAP/Bulk usage (p-22, p-23).
- External app loads hundreds of thousands of ERP accounts/contacts into Salesforce → Bulk API 2.0: asynchronous, create job / add data / close job, come back for results; respect batch, per-batch record and 150M/24h limits (p-24, p-25).
- Agent attaches a KMS article to a case via a SOAP service from a quick action → get the KMS WSDL, generate classes with WSDL2Apex, do the callout before any DML (p-26, p-27).
- Employees view payroll data via a Flow-invoked External Service → auth only through a Named Credential (not Flow); JSON response can be parsed, encrypted, stored and restricted; schema max 10 MB (p-28, p-29).
- Experience Cloud page lets sales users update ERP accounts via a REST callout from an LWC → plan for 10 s default timeout (raise up to 120 s), and no callout after pending DML/async/email in the same transaction (p-30, p-31).

## 5. Overlap

- **specify-salesforce-apis-for-proposed-integration-solution (B):** high. Same inbound API catalog and limits.
- **choosing-outbound-call-option-to-external-system (B):** high for the consumer half (External Services vs Apex callout vs others).
- **determine-standards-components-techniques-and-security-mechanisms (C):** high. Same APIs seen through "what standard the other side must support"; same session-ID/OAuth rules.
- **identify-performance-needs-and-integration-solutions (C):** medium. Shares the 200 / 2,000 records, 120 s timeout and 1 MB event facts.
- **identify-tradeoffs-limitations-and-constraints (B):** medium (limits).
- **Security batch (D):** low-medium (Named Credentials, session/OAuth).
- MuleSoft API-led content may also appear in **define-components (B)**.

## 6. Verdict

**merge into a single API-selection skill** (with specify-salesforce-apis, choosing-outbound-call-option and determine-standards). Reason: the agent action is the same as theirs (pick the inbound API or outbound mechanism and budget its limits), and separate skills would have overlapping descriptions. Put the limit numbers in a shared `references/limits.md`.

Outdated or suspect in the deck:
- The Bulk API 2.0 "15,000 batches, 10,000 records per batch" figures describe Bulk API 1.0. Bulk 2.0 makes batches internally; its current limit is 150M records per 24h.
- Streaming API is presented as PushTopic-era. Pub/Sub API is now the recommended subscription route.
- External Services schema-size and registration limits should be checked against current docs.
