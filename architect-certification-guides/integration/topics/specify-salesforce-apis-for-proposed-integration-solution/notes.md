# specify-salesforce-apis-for-proposed-integration-solution

Source: `slides.pdf` in this folder, read via OCR, 27 pages. OCR clean.

## 1. Decision

- "An external system needs to read/write/subscribe to Salesforce. Which Salesforce API should it use?"
- "Given constraints (volume, JSON vs XML, no Apex, no remote endpoint), which API fits?"

## 2. Decision rules

### API catalogue (p-03 to p-09)

| API | Style / protocol | Sync? | Format | Use for | Page |
|---|---|---|---|---|---|
| REST API | REST, resources as URIs, standard HTTP methods | Synchronous | JSON or XML | Record CRUD, search, lightweight clients | p-06 |
| SOAP API | SOAP web services, any language with WS support | Synchronous | XML only | Record CRUD, search, special calls such as `convertLead()` | p-07, p-25 |
| Bulk API 2.0 | REST-based, job model | Asynchronous | CSV | Query/insert/update/upsert/delete hundreds of thousands+ records | p-06 |
| Streaming API | CometD / Bayeux push, subscription | Asynchronous | JSON | Near-real-time streams of record changes or custom payloads (PushTopic, CDC, platform events) | p-07 |
| Metadata API | SOAP | Asynchronous | XML only | Retrieve/deploy configuration (objects, fields, layouts); underlies SF CLI and VS Code extensions | p-08 |
| Tooling API | REST and SOAP | Synchronous | JSON, XML, custom | Dev tooling: deploy Apex/VF/Aura, checkpoints, anonymous Apex, debug logs | p-08 |
| Connect REST API | REST | Synchronous (photos async) | JSON or XML | Custom UIs for Chatter, Experience Cloud, B2B Commerce, CMS content; mobile apps; Chatter notifications | p-09 |
| Analytics REST API | REST | Synchronous | JSON or XML | CRM Analytics datasets, lenses, dashboards | p-09 |

(Pub/Sub API is mentioned as an alternative subscriber on p-22; details live in define-components p-65.)

### Selection rules derived from the scenarios

| Requirement signal | API | Page |
|---|---|---|
| Very large one-time or recurring load (e.g. 2.5M records), need throughput, progress monitoring, retry of failed rows | Bulk API 2.0 | p-13, p-14 |
| Lightweight, JSON, no WSDL/XML, caller needs an immediate response | REST API | p-16, p-17 |
| Same, but needs custom logic, custom response or complex validation in the transaction | Apex REST service (`@RestResource`, `@HttpPost`) | p-17 |
| Remote system cannot expose an endpoint, needs SF changes near real time | Change Data Capture via Streaming API; remote subscribes (EMP Connector/CometD Java client or Pub/Sub API) | p-21, p-22 |
| Operation only SOAP offers (lead conversion) and no Apex allowed, remote developer available | SOAP API `convertLead()` | p-24, p-25 |
| Deploy configuration between orgs | Metadata API | p-08 |

### Concrete facts

| Fact | Page |
|---|---|
| Data Import Wizard caps at 50,000 records | p-13 |
| Bulk API 2.0 ingest flow: POST `/jobs/ingest` → note job ID → PUT CSV to `/jobs/ingest/<jobId>/batches` → PATCH to close job (start processing) → check status in Workbench or Setup "Bulk Data Load Jobs" → download successful and failed results | p-14 |
| `convertLead()` can convert to account + contact (+ optional opportunity), or to account + person account | p-25 |
| REST API is synchronous, so the caller gets the result immediately | p-17 |

## 3. Questions to ask first

1. Direction and initiator (remote calls in, or remote listens for SF events)?
2. Record volume per operation and frequency?
3. Must the caller get an immediate result?
4. Data format the client prefers (JSON, XML, CSV) and whether WSDL tooling is acceptable?
5. Is the operation plain CRUD, or does it need custom logic / a special call (convert lead, merge)?
6. Can the remote system expose an endpoint, or only act as a client/subscriber?
7. Apex developers available on the Salesforce side?
8. Is it data, metadata, Chatter/Experience, or Analytics assets?

## 4. Eval scenarios

- Migrate 2.5M ERP accounts; admin only knows Data Import Wizard (50k cap); need throughput, monitoring and reprocessing failures → Bulk API 2.0 ingest job with CSV, via Workbench; monitor in Setup; download failed records and reload (p-13, p-14, p-15).
- ERP button creates a SF user and must get immediate confirmation; avoid WSDL/XML → REST API (JSON, synchronous); Apex REST service with `@HttpPost` if custom logic/response needed (p-16, p-17, p-18).
- Account Phone/Email/Mailing Address changes must reach SAP ASAP; SAP cannot expose REST/SOAP endpoint → CDC on Account; SAP Java client with EMP Connector subscribes via CometD (or Pub/Sub API) and updates its record (p-21, p-22, p-23).
- Legacy CRM UI must convert SF leads; no Apex developer, Java developer available → SOAP API `convertLead()` called from Java client behind a button (p-24, p-25, p-26).

## 5. Overlap

- **define-components** (batch B): medium; REST/SOAP API call-in components, Pub/Sub, CDC.
- **identify-integration-pattern** (batch B): medium; Remote Call-In suitability table.
- **identify-tradeoffs** (batch B): medium; 200-record REST cap → Bulk API 2.0.
- **api-provider-and-consumer-design-considerations** (batch C): high likely; API choice from the consumer side.
- **build-scalable-integration-solution / identify-performance-needs** (batch C): medium; Bulk API for volume.
- Existing `arc-sf-jwt-bearer` / connected-app skill: authentication for whichever API is chosen.

## 6. Verdict

**merge into arc-sf-integration-pattern** (as `references/salesforce-apis.md`, also loadable by the batch C API-design skill) — choosing the inbound API is the Remote Call-In branch of the pattern decision; a separate skill would collide with batch C.

Outdated/notes: Streaming API described as CometD-first (Pub/Sub API is now Salesforce's recommended external subscriber); "CRM Analytics (formerly Tableau CRM)" naming is current-ish; GraphQL API and Composite resources are not covered at all, a gap worth adding to the reference.
