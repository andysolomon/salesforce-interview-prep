# classify-integration-data-confidential-secure-public

Deck: 34 pages. OCR good; p-09 (Field edit screenshot) and p-33 (diagram) checked against the text, nothing lost.

Note: the deck title says "Confidential/Secure/Public", but the Salesforce picklist it actually teaches has five levels (Public, Internal, Confidential, Restricted, Mission Critical) (p-21..p-23).

## 1. Decision
- "For the fields this integration moves, set the sensitivity level and the compliance categories, and say what follows from that (encryption, field access, monitoring, retention, which platform to host on)."
- "Write or bulk-load the data classification metadata for objects X/Y."

## 2. Decision rules

### Data classification field metadata (on every standard and custom field) (p-05, p-07)
| Attribute | What it records | Values / type |
|---|---|---|
| Compliance Categorization | Which laws or definitions apply to the field | Multi-select. Defaults: GDPR, CCPA, HIPAA, COPPA, PCI, PII, PersonalInfo (p-14..p-20) |
| Data Sensitivity Level | Impact if lost or exposed | Public, Internal, Confidential, Restricted, Mission Critical (p-21..p-23) |
| Field Usage | Lifecycle state | Active, Deprecate Candidate, Hidden (p-24) |
| Data Owner | Who is accountable for classification, security, quality | Lookup to User or Public Group (p-25) |

### Sensitivity level: pick the lowest level that fits
| Level | Who may see it | Deck examples |
|---|---|---|
| Public | Anyone, no restriction | product details, street name, course catalogue (p-21) |
| Internal | Employees and contractors; may go to customers/partners under NDA | internal memos, employee email, budgets, revenue forecasts (p-21) |
| Confidential | An approved subset of employees/contractors; may go to NDA parties | donor and alumni records, driver's licence details (p-22) |
| Restricted | Approved employees/contractors only; restricted by law, regulation, NDA or MSA | SSN, payment card data, federal tax info, financial data (p-22) |
| Mission Critical | A small approved group; restricted like Restricted AND must stay available, outage hurts the business seriously | emergency contacts, healthcare info, student records (p-23) |

### Compliance category: trigger -> category
| Data in the field | Category | Deck note |
|---|---|---|
| Personal data of EU residents (incl. special categories: health, ethnicity, beliefs, biometrics) | GDPR | needs a lawful basis, usually consent (p-14) |
| Personal data of California consumers (SSN, email, phone, purchase history...) | CCPA | right to know, right to delete (p-15) |
| US health information about an individual (PHI) | HIPAA | disclose only with patient consent; keep confidential yet available to authorised parties (p-16) |
| Data from children under 13 (US) | COPPA | parental notice and consent first (p-17) |
| Card numbers, cardholder data | PCI (PCI DSS) | restrict, track, monitor access; encrypt in transit over public networks (p-18) |
| Anything that can identify a person (SSN, TIN, passport, licence, card no., personal phone/address/email) | PII | (p-19) |
| External Experience Cloud user's personal fields to hide from other external users | PersonalInfo | enforced by Enhanced Personal Information Management (hides About Me, Address, Alias, Company, Department, Division, Email, Employee Number, Fax, Phone, Username...) (p-20) |
| Organisation (non-personal) data: company names, registration numbers, business phones | none; Public | (p-30) |

### How to set the values (p-07, p-08, p-10)
| Need | Tool |
|---|---|
| One field | Object Manager field edit (p-09) - but not every attribute is editable there (p-07) |
| Bulk / all attributes | Setup > Data Classification Upload (CSV of entity, field, sensitivity; max **10,000 rows** per file); start from Data Classification Download as the template (p-10) |
| Source-controlled / agent-driven | `CustomField` Metadata API (fields `securityClassification`, `complianceGroup`, `businessStatus`, `businessOwnerUser/Group`) (p-07) |
| Change Compliance Categorization or Sensitivity picklist values | Setup > Data Classification Settings (p-08) |
| Change Field Usage values | `StandardValueSet` metadata, value set `FieldBusinessStatus` (p-08) |
| Auto-fill a default sensitivity | "Use default data sensitivity level" in Data Classification Settings (p-08) |

### What classification drives (p-11, p-12)
| Classification used for | Mechanism |
|---|---|
| Field access | FLS; Classic Encryption or Shield Platform Encryption on sensitive fields |
| Monitoring | Event Monitoring alerts, e.g. on export of sensitive data |
| Reporting on classification | Custom report type whose primary object is **Entity Definition** (p-12) |
| Compliance, backup priority, retention/archival | policy inputs (p-11) |

### Hosting choice when PHI leaves Salesforce (p-32)
| Need | Option |
|---|---|
| HIPAA-grade isolated runtime for an external app | Heroku Private Spaces (Shield) |
| Encrypted Salesforce <-> Heroku Postgres sync | Heroku Shield Connect |

## 3. Questions to ask first
- Which fields cross the integration boundary, in each direction?
- Whose data is it (organisation vs. person; EU, California, US patients, children under 13, card holders, external community users)?
- Is any of it health, payment, government-ID or special-category data?
- Must the data stay available at all times (Mission Critical) or only be kept secret (Restricted)?
- Who is the accountable data owner (user or public group)?
- Where will the data be stored or virtualised outside Salesforce, and is that platform compliant?
- Does the org have Shield (Platform Encryption, Event Monitoring)?

## 4. Eval scenarios
- Pharma integrating Heroku B2C app; hospital/clinic names, registration numbers, business phones stored as Accounts -> classify as Public, no GDPR/HIPAA obligation (p-29, p-30).
- Same company; patient Contacts with name, home address, personal email, insurance and some health data -> personal data; at minimum GDPR and HIPAA apply; restrict to authorised staff (p-29, p-30).
- Patients order, consult and report side effects in the Heroku app; integration must be compliant -> host on HIPAA-compliant Heroku Private Spaces, sync with Heroku Shield Connect; tag health fields Compliance = HIPAA, Sensitivity = Restricted (p-31..p-33).
- (derived from p-22/p-23) Emergency contact field that must always be reachable -> Mission Critical, not just Restricted.
- (derived from p-10) Classify 15,000 fields in one go -> split across two CSV uploads (10,000-row limit) or deploy via CustomField metadata.

## 5. Overlap
- Batch A `identify-business-growth-and-regulatory-factors-for-integration-solutions`: high. Same regulations and literally the same Heroku Shield Connect answer (that deck p-20, p-21). 
- Batch D `security-solution-for-inbound-and-outbound-integrations`: medium. Its encryption-at-rest table (p-36/37 there) is the control that a Restricted/HIPAA classification triggers.
- Batch D `identify-integration-security-...`: low (mentions Shield bundle).

## 6. Verdict
`reference only (loaded by arc-sf-integration-security, and by batch A's requirements skill)` - the agent action (write classification metadata, pick encryption) is small and always part of a wider security or requirements task; the level and category tables are lookup material.
