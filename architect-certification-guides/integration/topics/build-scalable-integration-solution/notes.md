# build-scalable-integration-solution

Source: `slides.pdf` in this folder, read via OCR, 49 pages. OCR clean. Most of the deck is about org and data architecture at scale (large data volumes, skew, sharing) rather than integration mechanics.

## 1. Decision

- "This org (or a planned integration) will push millions of records or many users into Salesforce. What will break at scale, and how should the data model, data loads, deletes and extracts be designed to avoid it?"
- "Plan a large data load or purge into or out of Salesforce without lock errors, sharing-recalculation storms or timeouts."
- Secondary: "What data management plan and performance tests are needed?"

## 2. Decision rules

### Scalability factors: what goes wrong and how to fix it

| Factor | Threshold / impact | Mitigation (page) |
|---|---|---|
| Large data volume (LDV) | Slow queries, search, list views, reports; timeouts | Data modeling and governance; custom indexes, skinny tables, data virtualization; avoid skew; disable triggers and rules during loads (p-08) |
| User registration rate | Many users created on demand cause timeouts | Create users ahead of time (p-09) |
| Transaction complexity | Triggers, flows, UI, sync jobs and async events running together cause record locks | Prefer low-code; build pro-code on existing automation; run critical batch/sync jobs off-peak (p-10) |
| Org complexity | Recursive triggers cause locks; sharing calculations slow transactions | Avoid recursive triggers (p-11) |
| Role hierarchy | Deep hierarchies make sharing recalculation expensive | Don't mirror the org chart; merge roles with the same access; **at most 10 levels** (p-12, p-46) |
| Sharing rules | Recalculation on role change | **At most 100 ownership-based rules per object; at most 50 criteria-based per object**; defer sharing calculation during loads (p-13) |
| Org triggers | Too many triggers are hard to maintain | Trigger only if needed; **one trigger per object**; bulkify helpers; collections in DML and SOQL WHERE; disable during loads (p-14) |
| Data (parent) skew | **More than 10,000 children under one parent** slows queries, reports, sandbox refresh; causes locking | Keep under 10,000; spread excess children across other parents (p-15, p-19) |
| Ownership skew | **One user owns more than 10,000 records of one object**; big recalculation when that user changes role/group | Spread ownership; if unavoidable, take the owner out of the role hierarchy (p-16, p-19) |
| Lookup skew | Saving a child locks its lookup parents | Re-evaluate the data model (p-20) |

### LDV techniques by activity

| Activity | Technique and facts (page) |
|---|---|
| Reduce stored volume | External objects via Salesforce Connect (no org storage, real-time); Files Connect for third-party content (p-20, p-48) |
| Query | Selective (indexed) filters; the query optimizer uses index statistics (p-21). SOQL returns up to 50,000 records; SOSL up to 2,000 and is better for text search across objects (p-21). Batch Apex processes up to 50 million records (p-22). Bulk API query: up to 15 GB, split into fifteen 1 GB files (p-22). Skinny tables are enabled through Salesforce Support (p-22). |
| Load | Public Read/Write OWD avoids sharing calculation on load; Private triggers it (p-23). Set parent relationships after the load, because a parent is locked while each child is inserted (p-23). Add sharing rules after the load (p-24). Disable triggers (with a bypass switch in production), flows, assignment rules and other automation (p-24). |
| Delete | Bulk API for more than 1 million records; **hard delete** bypasses the Recycle Bin and frees storage at once (p-25, p-48). Soft-deleted records stay in the Recycle Bin **15 days**, still use storage, and must be filtered out of queries (p-48). Truncate a custom object from Object Management Settings (p-25). |
| Extract | Bulk API chunks results: **default 100,000 records, max 250,000** per chunk (p-26). **PK chunking** splits by record ID when a table has more than 10 million rows and field-value filtering is slow (p-26). |

### Data management plan (p-28 to p-34)

- Governance: usage, storage, access by external apps, security (portability, right to be forgotten), retention (p-29, p-30).
- Stewardship: data steward (quality, IT-business liaison); data custodian (structure, storage, movement, access) (p-31).
- Strategy questions: data types, storage location (Salesforce Connect, Heroku, external), size and growth, movement, duplicates, ownership, security model, encryption at rest and in transit, deletion and archiving (p-32 to p-34).

### Performance testing (p-36 to p-41)

| Test | Measures |
|---|---|
| Scalability test | Maximum capacity: response time, throughput, CPU, memory, network (p-37, p-38) |
| Load test | Realistic user growth: peak load, server throughput, response time below the breaking point, hardware robustness, number of applications (p-39, p-40) |
| Data monitoring | Logins, searches, report exports, page views, API calls, Apex runs; tools: System Overview, Storage Usage, Lightning Usage App, Real-Time Event Monitoring (p-41) |

## 3. Questions to ask first

- Record counts per object now, and growth per month or year.
- The largest parent-to-child ratios; the owners holding the most records.
- OWD and sharing model on the objects being loaded; role-hierarchy depth; number of sharing rules.
- Active triggers, flows and assignment rules on the target objects; is there a bypass switch?
- Load or purge size and the time window (off-peak?).
- Must the data live in Salesforce, or can it be virtualized?
- Retention and right-to-be-forgotten requirements.

## 4. Eval scenarios

- Logistics company with millions of daily records sees slow pages and timeouts → avoid parent skew (keep under 10,000 children), use selective queries, Batch Apex and Bulk API for large sets, request skinny tables (p-43, p-44).
- Role hierarchy mirrors a deep corporate org chart; restructuring roles makes the org slow → design roles around record-access needs, merge redundant roles, keep under 10 levels (p-45, p-46).
- Hundreds of thousands of records backed up on premises must be purged, and stored volume reduced long-term → Bulk API **hard delete** (not soft delete, which keeps them 15 days); move bulk data external and surface it via Salesforce Connect (p-47, p-48).

## 5. Overlap

- **identify-performance-needs-and-integration-solutions (C):** medium-high. Both cover throughput, Bulk API thresholds and Salesforce Connect for volume.
- **performance-monitoring-needs-for-integration-requirements (E):** medium for the testing and monitoring section (p-36 to p-41).
- **identify-business-growth-and-regulatory-factors (A):** medium for growth, retention and right to be forgotten.
- **identify-functional-and-non-functional-integration-requirements (A):** low-medium (scalability as an NFR).
- **classify-integration-data (D):** low (encryption, governance).

## 6. Verdict

**Merge into a scale/volume skill** together with identify-performance-needs. The load and delete playbook goes in a reference file the skill loads (`references/ldv-data-loads.md`). The data-governance pages (p-28 to p-34) are reference only, loaded by A's requirements skill. The testing pages go to E's monitoring skill. Reason: the agent action here, planning a large load, purge or extract without locks or recalculation storms, is real and concrete. Most of the rest is general org architecture.

Notes on dates:
- "15 GB in fifteen 1 GB files", the chunk sizes and manual PK chunking are Bulk API 1.0 behavior. Bulk API 2.0 chunks automatically.
- The 100 ownership-based / 50 criteria-based sharing-rule figures are guidance; the platform hard limit differs (300 total per object, 50 criteria-based).
