# identify-crm-success-factors-for-integration-requirements

Source: 34 pages (p-01..p-34). OCR clean; p-32 is a section divider (checked image).

## 1. Decision
- "Before starting this integration project, which governance factors (vision, backlog, change control, data management, communication, operating model) must be in place or captured as requirements for it to succeed?"

## 2. Decision rules
No technical rules or limits. Content is Salesforce's lean governance framework.

Governance benefits (p-07, p-08): systems compliance (security/privacy requirements defined and met), risk assessment (threats and mitigations identified), cost efficiency, ability to adapt to change.

Framework elements (p-05, p-09): technology team, business units, end users, core committees (executives + business-unit reps), five key processes, operating model (number of orgs, governance frameworks, level of autonomy per business entity).

Roles (p-17..p-19):

| Group | Owns |
|---|---|
| IT (admins, developers) | Builds/maintains customizations, release schedules, system testing, support; partners with business |
| Business units | Budgets, user onboarding, end-user feedback, product owners who prioritise the backlog |
| End users | Use the features; key reps should join decisions and give feedback |

Five key processes (p-21..p-31) with failure symptoms:

| Process | Purpose | If missing |
|---|---|---|
| Vision & strategy | Why, how, success measures; written in business terms, no technology | Low-value work, misalignment, budget overruns, low adoption |
| Business backlog | Prioritised requirements from people who know Salesforce capabilities, cost, duration | Duplicate builds (incl. features arriving in an upcoming release), overruns, cross-team breakage, dependency issues |
| Technical change control | SDLC, technical governance, release cadence | Instability from missing regression testing, tech debt, effort on non-essentials |
| Data architecture & management | Modelling, migration, backup, archive, interaction with other systems | Slow migrations, duplicates, unused custom fields, hard integration due to poor mapping, LDV cost/perf |
| Communication strategy | All stakeholders informed and heard; one official channel | Misalignment, low adoption, poor decisions |

Principles (p-11..p-15): explain the value; decide when/how to govern; add "principle checkpoints" at solution design, solution approval (before SoW), architecture reviews, and change/release management; manage the principle lifecycle (created by, updated by, owner, version, status, review date, retirement date); review is event-triggered (business plan, IT strategy, new project, new skills/features), final say with enterprise architecture or the most senior IT person.

## 3. Questions to ask first
- Operating model: how many orgs, which governance framework, how much autonomy per business unit?
- Is there a written vision/strategy and success measures for this integration?
- Who is product owner; is there a prioritised backlog?
- What SDLC, environments, release cadence and regression testing exist?
- Who owns the data model and the mapping to external systems?
- What is the communication channel to end users?

## 4. Eval scenarios
- Company integrating Salesforce with middleware and ERP across divisions; wants efficient delivery and good adoption → define vision & strategy, prioritised business requirements, SDLC/change control, data governance, and a communication channel so end users understand the change; the operating model (orgs, frameworks, autonomy) shapes scope and delivery (p-33, p-34).

## 5. Overlap
- identify-functional-and-non-functional-integration-requirements (A): requirements capture; ~15%.
- Batch E build-resilience-for-system-updates: release cadence and regression testing; ~15%.
- Otherwise little overlap; this is programme governance, not integration design.

## 6. Verdict
drop (exam-only) - generic governance with no decision an agent makes for a user; keep one line in arc-sf-integration-requirements asking for the operating model (orgs, autonomy) and data owner, since those change integration scope.
