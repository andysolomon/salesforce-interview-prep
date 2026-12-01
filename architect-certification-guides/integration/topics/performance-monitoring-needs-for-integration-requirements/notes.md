# Performance monitoring needs for integration requirements

Source: `slides.pdf` in this folder, read via OCR (39 pages, OCR clean; tables on p-08, p-12, p-18 read fine). Covers Event Monitoring (Event Log Files), Real-Time Events, Event Studio, Lightning URI event, UI telemetry timing events, Experienced Page Time, plus 2 scenarios.

## 1. Decision

- "How do we monitor this integration's performance and usage (integration user logins, API request volume, slow requests, traffic spikes)?"
- "Alert us when the integration user logs in unusually / is attacked."
- "Which Salesforce tool measures page or API performance here?"

## 2. Decision rules

### Pick the tool

| Need | Tool | Page |
|---|---|---|
| Historical, granular activity (logins, API calls, Apex, callouts, reports, page loads) for trend analysis | Event Monitoring → EventLogFile | p-07, p-08 |
| Near-real-time alert or block on activity | Real-Time Events (stream, store, or transaction security policy) | p-15, p-18 |
| Which publishers/subscribers use the event bus, volumes and last times | Event Studio (Setup) — ranges 15 min, 1 h, 24 h, 7 days | p-20 |
| Lightning page load time and why it deviated | Lightning URI event (LightningUri store / LightningUriEventStream) | p-22 to p-24 |
| Browser network timing | UI telemetry Resource Timing and Navigation Timing ELF types | p-26 to p-28 |
| Page load users experience | EPT: `?eptVisible=1`, Debug Mode, Lightning Usage App, custom report types, Event Monitoring | p-30 to p-33 |

### Event Monitoring facts
| Fact | Page |
|---|---|
| Part of Salesforce Shield; uses: data intelligence, security, optimization | p-07 |
| 50+ event types: login/logout, URI, Lightning performance and errors, page loads, SOAP/REST/Bulk API calls and total usage, Apex executions/callouts/triggers/exceptions, reports | p-08 |
| API-only, except the built-in Event Monitoring Analytics app | p-09 |
| One EventLogFile record per log; data in `LogFile` field, base64; schema per EventType described by `LogFileFieldNames` / `LogFileFieldTypes` | p-09, p-10 |
| Developer Edition: all types free. Enterprise/Unlimited/Performance: free only Insecure External Assets, Login, Logout, API Total Usage; rest is paid | p-10 |
| Log file available 24 h after the activity | p-11 |
| Retention 1 day by default; 30 days for EE/UE/PE at extra cost | p-11 |
| Access: ELF Browser in Setup (CSV download, up to 1 year of data per deck), Developer Console, REST `query` resource or SOAP `query()` on EventLogFile | p-12 |
| Download URL `<domain>/servlet/servlet.FileDownload?file=<id>`; visualize in Event Monitoring Analytics app or Splunk, FairWarning, New Relic, custom | p-13 |

### Real-Time Events
| Fact | Page |
|---|---|
| Categories: authentication (unusual browser/IP login, logout, login-as), data access (list views, reports, sensitive queries, Bulk API result download), threat detection (credential stuffing, report anomaly, session hijacking), page access, mobile security (extra license) | p-15 to p-17 |
| Enable in Event Manager; each event can be streamed (external monitor subscribes), stored (big object, 6 months, query by Bulk API / Batch Apex / SOQL on primary index + date), or evaluated by transaction security policy (API, list view, login, report events) | p-18 |
| Example: ApiAnomalyEvent stored as big object and reported on, plus streamed | p-19 |

### Lightning URI event fields (p-23, p-24)
`EffectivePageTime` (ms until interactive), `HasEffectivePageTimeDeviation`, `EffectivePageTimeDeviationReason` (PageInDom = cache, PageHasError, PageNotLoaded, PreviousPageNotLoaded, InteractionsBeforePageLoaded, PageInBackgroundBeforeLoaded), `EffectivePageTimeDeviationErrorType`.

### EPT methods (p-30 to p-33)
| Method | Note |
|---|---|
| `?eptVisible=1` URL parameter | Low impact — preferred over Debug Mode |
| Lightning Component Debug Mode | Shows EPT + bandwidth but disables caching and minification → slows pages |
| Lightning Usage App | Most viewed / slowest pages, by browser |
| Custom report types on LightningUsageByBrowserMetrics, ...ByAppTypeMetrics, ...ByPageMetrics, ...ByFlexiPageMetrics | |
| Event Monitoring: Lightning Page View, Apex REST API, Lightning Error, Lightning Interaction, Lightning Performance | |

## 3. Questions to ask first
1. Historical analysis or real-time alert/block?
2. Is Shield / Event Monitoring add-on licensed? (Otherwise only Login, Logout, API Total Usage, Insecure External Assets with 1-day retention.)
3. Which activity: API calls by integration user, Apex callouts, event bus traffic, UI page loads?
4. Required retention and latency (24 h delay, 1 day vs. 30 days, 6-month big object)?
5. Where will data be visualized (Analytics app, Splunk/New Relic, custom)?
6. Is there a dedicated integration user / connected app to filter on?

## 4. Eval scenarios
- External app queries products via REST API (Remote Call-In); company wants security and to spot peak usage and performance issues → Event Monitoring; filter REST API events on the integration user's Id, plus login events; load ELF data into a visualization tool to spot spikes (p-35, p-36).
- An integration client may be compromised in a breach; notify on unusual logins from it → Real-Time Events: stream login event to a platform event-triggered flow that emails the admin when the integration user logs in from an unusual browser/IP; also enable credential stuffing event (p-37, p-38).

## 5. Overlap
- **reporting-needs-for-integration-monitoring (E)**: very high — same tools (EventLogFile, Real-Time Events, Event Manager), that deck goes deeper into event schemas and transaction security policies.
- **identify-performance-needs-and-integration-solutions (C)**: medium — performance needs vs. performance monitoring; check whether C also covers Event Monitoring.
- **security-solution-for-inbound-and-outbound-integrations / identify-integration-security... (D)**: medium — threat detection, transaction security, login anomaly alerts.
- UI-only parts (EPT, Lightning URI, telemetry timing) have little to do with integration.

## 6. Verdict
`merge into reporting-needs-for-integration-monitoring` (one monitoring skill) — same toolset; keep the UI/EPT material as a reference file only, since it rarely answers an integration question.

## Outdated / verify
- "Available 24 h after the activity" and "deleted after 1 day / 30 days" (p-11) vs. "up to 1 year" in ELF Browser (p-12) conflict. Hourly event log files exist (available within hours), and the reporting deck mentions the newer Event Log Object framework (30 days stored, 15-day query window). Verify current retention before putting numbers in a skill.
- REST example uses API v55.0 (p-12) — dated.
- EMP Connector / CometD for streaming real-time events: Pub/Sub API is current.
