# identify-integration-pattern-that-meets-business-requirements

Source: `slides.pdf` in this folder, read via OCR, 60 pages (p-23 and p-31 tables read from images).

## 1. Decision

- "Salesforce and system X need to exchange this data / trigger this process. Which integration pattern fits, and which Salesforce mechanism implements it?"
- "Is this process, data or virtual integration?" (p-08)
- "Should Salesforce call out, should the remote system call in, should data be copied in batch, or should it stay in the remote system and be viewed live?"

## 2. Decision rules

### Integration categories (p-07, p-08)

| Category | Focus | Typical signal |
|---|---|---|
| Process integration | Extending a business process across systems; events trigger work in another system | "when X happens here, do Y there" |
| Data integration | Syncing data between systems; integrity, governance, data flow, migration | "keep these records in step", "load data" |
| Virtual integration | Users work with data that stays in the external source, accessed live, no replication | "don't copy it into Salesforce" |

### Pattern selector (p-05, p-06, p-09)

| Pattern | Direction | Timing | Pick when |
|---|---|---|---|
| Remote Process Invocation: Request and Reply | SF -> remote | Synchronous; reply handled in the same transaction (p-11) | User or process needs the remote answer right away |
| Remote Process Invocation: Fire and Forget | SF -> remote | Asynchronous; remote acks receipt, processes later, may update SF in a separate transaction (p-16, p-17) | No immediate response needed |
| Batch Data Synchronization | Either way | Periodic (daily/weekly), large volumes, out of business hours (p-21) | Bulk export/transform/load, one-time or recurring |
| Remote Call-In | Remote -> SF | Usually synchronous API calls (p-25) | External system must create/read/update/delete SF data |
| Data Virtualization | SF reads/writes remote live | Real time, nothing stored in SF (p-29) | Large or externally-owned data users must see/edit without copying |
| UI Update Based on Data Changes | SF/remote -> SF UI | Real time push to the open UI (p-33) | Users must see a change without refreshing (and losing unsaved work) |
| Publish/Subscribe (Platform Events) | Either way | Event-driven; producer, channel (event bus), consumer (p-36) | Decoupled notification of business events to one or many consumers |

### Solution suitability tables

Request and Reply (p-14):

| Solution | Suitability |
|---|---|
| External Services | Best |
| Synchronous SOAP/REST callout from a Lightning component | Best |
| Synchronous SOAP/REST callout from a Visualforce page or button | Best |
| Synchronous SOAP/REST callout from batch Apex | Suboptimal |

Fire and Forget (p-19):

| Solution | Suitability |
|---|---|
| Process-driven Platform Events | Best |
| Customization-driven (Apex) Platform Events | Good |
| Workflow-driven Outbound Messaging (with or without callback) | Good |
| Async SOAP/REST callout from Lightning component or Visualforce | Suboptimal |
| Async SOAP/REST callout from a (synchronous) Apex trigger | Suboptimal |
| Async SOAP/REST callout from batch Apex | Suboptimal |

Note: p-16 says flow-driven outbound messaging is "the recommended solution", while p-19 ranks platform events above it. Treat platform events as the default and outbound messaging as the low-code SOAP option.

Batch Data Synchronization (p-23):

| Solution | Source -> Target | Suitability |
|---|---|---|
| Change Data Capture | SF -> remote | Best |
| ETL tool replication | Remote -> SF | Best |
| ETL tool replication | SF -> remote | Good |
| Remote Call-In | Remote -> SF | Suboptimal |
| Remote Process Invocation | SF -> remote | Suboptimal |

Remote Call-In (p-25, p-27):

| Solution | Suitability |
|---|---|
| SOAP API | Best |
| REST API | Best |
| Bulk API 2.0 | Optimal for large data volumes |
| Apex Web Service (SOAP) | Suboptimal; only when full transactional control or custom logic is required |
| Apex REST Service | Suboptimal; same reason |

Data Virtualization (p-31):

| Solution | Suitability |
|---|---|
| Salesforce Connect (external data source + external objects; writable external objects optional, p-29) | Best |
| Synchronous REST/SOAP callout from Lightning component, Visualforce page or button | Suboptimal |

UI Update (p-33): Streaming API is the recommended mechanism; a platform event or PushTopic carries the change; a custom Lightning component or Visualforce page displays it.

### Concrete facts cited

- Reports on external objects work but cross filters and bucket fields are not supported (p-55).
- Chatter feeds can be enabled on external objects (p-55).
- Remote Call-In example authenticates, gets a session, then posts the update (p-26).

## 3. Questions to ask first

1. Which system starts the interaction: Salesforce, the remote system, or a schedule?
2. Does the user or calling process need the remote answer before continuing (sync), or is an acknowledgement enough (async)?
3. Is the job moving a business process, copying data, or showing data that should stay remote?
4. Data volume per run and frequency (single record vs hundreds of thousands; real time vs end of day)?
5. What protocols does the remote system expose (REST with OpenAPI spec, SOAP/WSDL, none)?
6. Must data live in Salesforce (reporting, sharing, offline) or is live access enough?
7. Is there an open Salesforce UI that must refresh when the data changes?
8. Is there an ETL/middleware tool available?
9. Declarative-only constraint, or are Apex developers available?

## 4. Eval scenarios

- LWC on Opportunity; on Closed Won, create a sales order in ERP and show confirmation immediately → Request and Reply; Apex sync REST/SOAP callout from the LWC, toast on success (p-42, p-43, p-44).
- Account rating changed in SF must reach SOAP-based ERP; user need not wait → Fire and Forget; record-triggered flow sends outbound message; ERP listener returns ack, processes later (p-45, p-46, p-47).
- Hundreds of thousands of WFM events for the fiscal year, plus new future events added at end of day → Batch Data Synchronization with an ETL tool (initial load + nightly) (p-48, p-49, p-50).
- WFM is master for employee contact data; push updates to SF User records automatically → Remote Call-In; WFM calls SF REST or SOAP API synchronously (p-51, p-52, p-53).
- Millions of performance reviews in WFM; execs want to see, report and Chatter on them without loading them → Data Virtualization with Salesforce Connect; Chatter on the external object; reports work minus cross filters/bucket fields (p-54, p-55, p-56).
- Payment app confirms payment; agent's case LWC should update live → UI Update Based on Data Changes; payment app publishes a platform event; LWC subscribes and shows a toast (p-57, p-58, p-59).
- Generic: opportunity Closed Won should tell order management to create an order → Publish/Subscribe with a platform event (p-37).
- Generic: agent's work schedule change → record-triggered flow outbound message to WFM (p-18).

## 5. Overlap

- **define-components-for-integration-solution** (batch B): very high. Same six patterns, same solution lists, adds the component checklist per solution. Should merge.
- **choosing-outbound-call-option-to-external-system** (batch B): high on the Request/Reply and Fire/Forget branches (External Services vs Apex REST/SOAP vs outbound messaging).
- **specify-salesforce-apis-for-proposed-integration-solution** (batch B): medium; covers the Remote Call-In branch (REST vs SOAP vs Bulk) and CDC/Streaming.
- **inventory-systems-and-integration-patterns** (batch A): likely medium to high; any pattern catalogue there duplicates this.
- **build-scalable-integration-solution / identify-performance-needs** (batch C): low to medium; Bulk API and volume thresholds.
- **error-handling-for-integration-options** (batch E): low; per-pattern error handling likely references these same solutions.

## 6. Verdict

**standalone skill** — this is the central decision an agent makes for any integration request; it becomes the core of `arc-sf-integration-pattern`, with the other batch B topics folded in as reference files.

Outdated in deck: "Workflow-driven outbound messaging" and Process Builder (both retired; use record-triggered flows); PushTopic is legacy streaming (prefer platform events / CDC); Visualforce options are legacy UI; Remote Call-In example uses a session ID.
