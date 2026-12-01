# identify-performance-needs-and-integration-solutions

Source: `slides.pdf` in this folder, read via OCR, 28 pages. OCR clean.

## 1. Decision

- "Given the volume, response time, latency and concurrency of this integration, which pattern and mechanism should be used: synchronous callout, Continuation, fire-and-forget event, Bulk API, CDC, or Salesforce Connect?"
- "This integration or UI is slow or hitting limits. How do we raise throughput and cut latency?"

## 2. Decision rules

### Pattern by performance profile

| Pattern | Fits when | Facts (page) |
|---|---|---|
| Remote Process Invocation, Request & Reply | Small volume, real-time, the user waits for the answer | Callout timeout configurable up to 120 s; the remote side must respond with low latency (p-06). If the remote side may be slow, use an async callout (**Continuation**) to stay inside synchronous Apex limits; it still counts as request-reply because the reply comes back through a callback (p-06). |
| Remote Process Invocation, Fire & Forget | Salesforce does not wait; timeliness is secondary | Volume limits depend on the mechanism; **platform event max message 1 MB**, which can be exceeded by hundreds of custom fields or many long text areas (p-07). Control returns at once or after an acknowledged hand-off (p-07). |
| Batch Data Synchronization | Periodic bulk sync | More than 2,000 records: Bulk API 2.0. Change Data Capture for near-real-time changes to an external store. Jobs must finish inside the batch window; business-hours batches cause contention; segment data (record types, filters) to avoid it (p-08). |
| Remote Call-In | External system writes to or reads from Salesforce | REST/SOAP: 200 records per create/update/delete call; more than 2,000: Bulk API 2.0 (p-04, p-09). query()/queryMore() return up to 2,000 rows per call (p-09). Blob upload max: **2 GB for ContentVersion, 500 MB for other standard objects** (p-05, p-09). REST/SOAP are synchronous; sessions time out when idle; **each SOQL query times out at 120 s** (p-09). |
| Data Virtualization | Users need live external data without copying it | Synchronous Apex callouts for small, real-time volumes (120 s max timeout); Salesforce Connect for real-time access (p-10). Prefer Salesforce Connect when the source speaks OData (p-27). |

### Concurrency limit (p-25)

- Concurrent long-running synchronous requests (over **5 seconds**) are capped per org. The cap scales with licenses: **10 for 1,000 licenses or fewer, 20 at 2,000, 30 at 3,000, up to 50 at 5,000 or more**.
- Callout wait time does **not** count toward the long-running limit.
- Async requests are exempt. For long callouts from the UI, use Continuations (the response arrives in a callback method).

### Throughput and latency techniques

| Goal | Technique (page) |
|---|---|
| Throughput (load = transactions x concurrent users x request complexity) (p-12) | Async processing (fewer bottlenecks, but slower individual response); bulkify DML and callouts; SOSL for text search and SOQL for retrieval; Platform Cache for session and org data (p-13) |
| Latency, including perceived performance (p-14) | Lean single-purpose reports; filters using equals/not-equals rather than contains, and no filtering on formula fields; simpler sharing; LWC + Lightning Data Service + client-side sort/filter (p-15) |
| Tool choice | Judge a tool on timing (sync vs async), volume (bulk vs single) and object scope (one object or many per transaction) (p-16) |

## 3. Questions to ask first

- Records per transaction, per run, per day.
- Does a user wait for the result? What response time is acceptable?
- How fast and how reliably does the remote system respond (typical and worst case)?
- How many users run it at the same time? How many licenses does the org have (concurrency cap)?
- Does the data need to be copied into Salesforce, or only viewed and edited live? Does the source support OData?
- Payload width (field count, long text, blobs and their size).
- Is there a batch window? Do business hours overlap with sync jobs?

## 4. Eval scenarios

- Sales reps view and edit one ERP order at a time from a custom UI and need an immediate answer → Request & Reply: synchronous Apex REST/SOAP callout from an LWC (p-20, p-21).
- Account/contact edits must propagate to an external case system; the user doesn't wait; only a few custom fields → Fire & Forget: record-triggered flow publishing a platform event or sending an outbound message; well under the 1 MB event limit (p-22, p-23).
- About 100 concurrent HR users run an LWC whose HRIS updates take more than 5 s → risk hitting the concurrent long-running cap (10 at 1,000 licenses or fewer, scaling to 50 max); use async / Continuation callouts, which are exempt and return through a callback (p-24, p-25).
- Sales users need real-time view/edit of thousands of ERP orders, one at a time; the ERP speaks OData → Salesforce Connect with the OData 2.0/4.0/4.01 adapter, in preference to synchronous callouts (p-26, p-27).

## 5. Overlap

- **identify-integration-pattern-that-meets-business-requirements (B):** high. Same five patterns; this deck adds the volume and latency criteria.
- **build-scalable-integration-solution (C):** medium-high (throughput, Bulk API, Salesforce Connect, LDV).
- **api-provider-and-consumer-design-considerations (C):** medium (200 / 2,000, 120 s, 1 MB).
- **identify-tradeoffs-limitations-and-constraints (B):** medium (limits).
- **performance-monitoring-needs-for-integration-requirements (E):** low-medium (latency and throughput metrics).
- **identify-functional-and-non-functional-integration-requirements (A):** medium (performance as an NFR).

## 6. Verdict

**Merge into a scale/volume skill** together with build-scalable. Feed its pattern-by-volume table into B's pattern-selection skill as decision criteria. Reason: on its own it is the pattern decision with numbers added. The numbers (and the concurrency and Continuation rules) are what an agent actually needs when sizing a design.

Notes on dates:
- The OData 4.01 adapter and license-scaled concurrency limits look current.
- The 5-second long-running threshold should be checked against current docs.
