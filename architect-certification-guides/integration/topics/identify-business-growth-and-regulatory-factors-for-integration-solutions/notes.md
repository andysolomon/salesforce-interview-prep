# identify-business-growth-and-regulatory-factors-for-integration-solutions

Source: 22 pages (p-01..p-22). OCR clean; diagrams p-18, p-21 checked via text (hub middleware; Heroku Private Spaces + Shield Connect).

## 1. Decision
- "The company is expanding (new countries, acquisitions, more customers) or entering a regulated region - how must the integration architecture change?"
- "Which regulations (GDPR, LGPD, PIPL...) apply to this integration and what do they force (deletion APIs, residency, separate org)?"

## 2. Decision rules

Growth factors (p-07):

| Factor | Effect on integration | Typical response |
|---|---|---|
| New business sector (new country office, acquisition) | Extra enterprise systems to integrate; maybe a separate org | Replace point-to-point with middleware so new systems plug in without touching Salesforce (p-17) |
| Customer base expansion (marketing) | Volumes grow | Revisit integrations for scalability (p-07) |

Regulatory factors (p-08, p-09):

| Regulation | Key areas / rule | Integration implication | Page |
|---|---|---|---|
| GDPR (EU) | Six areas: consent, security, transparency & accountability, restricted processing, portability, right to be forgotten | APIs to automate deletion when data no longer needed; APIs, Data Loader or AppExchange apps for portability exports; Individual object, roles, permissions for consent and access | p-08, p-17 |
| LGPD (Brazil) | Named as similar privacy law | Treat like GDPR | p-09 |
| PIPL (China) | Personal info of Chinese citizens may not be stored outside China | Regional storage or a multi-org strategy (separate org in-region) | p-09, p-20 |

Design considerations (p-10..p-12):

| Consideration | What it means |
|---|---|
| Interpretation of law | Design to the company's own legal interpretation: definitions of regulated data, sector-specific data, thresholds, local investment vs forecast, residency and processing rules |
| Documentation | Document Salesforce data flows: logical entities and systems of record, physical entities/attributes, processing activities, outbound interfaces/APIs, external and primary keys |
| Multi-org / point of presence | Separate local org hosting local data; may need data hosting, hashing/redaction, inbound APIs and composite services, two-way replication |
| User experience | Keep a consistent global UX; locale-driven dynamic components (e.g. dynamic display in an LWC that integrates with an external system) |
| Clear principles | Organisational, technical and UX principles that guide low-level design and user stories |

## 3. Questions to ask first
- Which countries/regions will data subjects and operations be in, now and planned?
- Which regulations does legal say apply, and how does the company interpret them (residency, processing location, thresholds)?
- Planned acquisitions: will they share the org? Bring their own ERP/systems?
- Is current integration point-to-point? Is there middleware?
- Expected growth in customers/volume.
- What regulated data (personal, health, payment) flows through which integrations?

## 4. Eval scenarios
- Orders sent to ERP via point-to-point outbound messaging; acquiring a French company that shares the org but keeps its own ERP; more acquisitions with unknown ERPs coming → new business sector + GDPR; introduce middleware (with a transitional DB doing all transformation) so Salesforce integrates once; use Individual object, roles, permissions, APIs for GDPR areas (p-16..p-18).
- Pharmacists order via a Heroku web app (personal data) integrated by Heroku Connect; expanding into China → customer base expansion + new sector + PIPL; separate Salesforce org for China, move web app to Heroku Private Spaces for geographic isolation, Heroku Shield Connect to sync with both orgs (p-19..p-21).

## 5. Overlap
- Batch D classify-integration-data-confidential-secure-public: regulated-data classification and PII handling; ~30%.
- Batch C build-scalable-integration-solution: customer-base growth = scalability; ~20%.
- Batch B define-components (middleware hub vs point-to-point); ~20%.
- identify-functional-and-non-functional-integration-requirements (A): compliance and scalability are NFR categories; ~30%.

## 6. Verdict
merge into arc-sf-integration-requirements (as growth/regulatory questions and an NFR "compliance/residency" checklist) - no separate build action; the regulation table is a reference file.

## Outdated / suspect
- Hyperforce data residency is now the first answer for many residency needs before a separate org; deck does not mention it.
- The China answer is idealised: Salesforce and Heroku do not run standard regions in mainland China (Salesforce's China offering is via a partner cloud). Treat the scenario as exam logic ("residency → in-region org"), not a deployable recipe.
- Heroku Shield Connect: Heroku product names/tiers change; verify before recommending.
