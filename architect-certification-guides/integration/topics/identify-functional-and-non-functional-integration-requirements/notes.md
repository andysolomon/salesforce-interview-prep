# identify-functional-and-non-functional-integration-requirements

Source: 20 pages (p-01..p-20). OCR clean for text; diagrams p-15 and p-19 read from images (frequency/volume/performance/scalability grid).

## 1. Decision
- "Turn this business need into integration requirements: list the functional requirements (what each flow does) and the non-functional ones (frequency, data volume, latency, security/compliance, scalability, maintainability, retention, resilience) per flow."
- This output is the input every pattern/API/security choice needs.

## 2. Decision rules

| Kind | Definition (paraphrased) | Traits | Example | Page |
|---|---|---|---|---|
| Functional | What the system does, under which conditions, so users can finish a task | Mandatory; set the outcome; drive the architecture; gathered with end users | Opportunity set to Closed Won sends data to ERP to create an order | p-04, p-06 |
| Non-functional | How well a function must perform (quality attributes) | Types: data retention, data volume, maintainability, performance, resilience, scalability, security | Quick action fetching ERP order data returns in under 5 seconds | p-04, p-07 |

NFR dimensions used in the worked solutions, per flow:

| Dimension | Values used | Page |
|---|---|---|
| Frequency | Once a day (scheduled); once an hour; real time | p-14, p-15, p-17, p-19 |
| Data volume | Delta only (new + changed records); requested records only | p-14, p-18 |
| Performance | < 5 s for a user-initiated real-time request | p-14, p-15 |
| Scalability / maintainability | New market rollout by configuration only, no development | p-14, p-15 |
| Security / compliance | PCI compliance for card data | p-18, p-19 |

Rules of thumb from the examples:
- Master/reference data owned elsewhere (products) → scheduled, delta-only sync into Salesforce (p-14).
- Calculations owned by the remote engine (pricing) → real-time request per line item, latency bound, requested records only; do not re-implement in Salesforce (p-12..p-14).
- Transactions created in Salesforce that the remote must process now (orders) → real-time send (p-13, p-14).
- Status that agents need during a live call (payment status) → real-time push, requested records only (p-17, p-18).
- Slow-changing sensitive data (card details) → periodic delta sync plus the relevant compliance regime (PCI) (p-17, p-18).
- Express each FR as "actor must be able to ... when ..."; each NFR as a measurable value tied to one flow.

## 3. Questions to ask first
- Actors and triggers: who/what starts each flow (user action, record change, schedule, remote event)?
- System of record for each entity (products, prices, orders, payments)?
- For each flow: required freshness (real time / hourly / daily), volume (full vs delta; records per run; peak), latency target for user-facing calls.
- Data sensitivity and regimes (PCI, GDPR, HIPAA...), retention needs.
- Growth/rollout plans (new markets by config only?).
- Resilience expectations (what if the remote is down?).

## 4. Eval scenarios
- Call centre agents take orders in Salesforce; product list and prices must be current; ERP masters products/prices and owns the pricing engine; ERP must process final orders in real time → FR: see current products; request price per line item from ERP in real time; orders created in Salesforce appear in ERP in real time. NFR: products daily as deltas; prices real time, requested records, < 5 s; orders real time, requested records; new market rollout by configuration only (p-12..p-15).
- Customer pays via web app integrated with payment app; app stores card data and blocks cards added < 1 hour ago; agents need payment status and card info in Salesforce during calls → FR: agent sees current payment status and card info during the call. NFR: card info hourly as deltas; payment status real time, requested records; PCI compliance for card data (p-16..p-19).

## 5. Overlap
- identify-business-growth-and-regulatory-factors (A): compliance and scalability NFRs; ~30%.
- Batch C identify-performance-needs-and-integration-solutions and build-scalable-integration-solution: performance/volume NFRs drive those; ~30%.
- Batch D classify-integration-data: security/compliance NFR; ~20%.
- Batch E performance-monitoring/reporting-needs: NFRs become monitoring thresholds; ~15%.
- Batch B identify-integration-pattern: consumes these requirements (frequency + sync/async + volume → pattern); ~30%.

## 6. Verdict
standalone skill (the anchor of arc-sf-integration-requirements) - producing a per-flow FR/NFR table is a concrete task an agent is asked to do, and it is the input contract for the batch B/C/D skills.

## Notes
- Deck text p-14 says price updates are "sent from the ERP in real time"; the diagram shows prices requested by Salesforce on save with a < 5 s bound. Treat as a real-time request/reply.
