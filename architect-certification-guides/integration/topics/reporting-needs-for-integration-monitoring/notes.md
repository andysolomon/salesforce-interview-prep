# Reporting needs for integration monitoring

Source: `slides.pdf` in this folder, read via OCR (50 pages, clean OCR; I checked the p-05 diagram against its page image). The deck goes deeper into Event Monitoring event types and their fields, the Custom Component Instrumentation API, Real-Time Event Monitoring and Transaction Security. It ends with 3 scenarios.

## 1. Decision

- "Build a report or alert for this integration: API errors, Bulk job failures, slow inbound requests, Salesforce Connect usage."
- "Which event type and fields hold the data I need? Can that event be streamed, stored, or used in a policy?"

## 2. Decision rules

### Reporting need → event types (p-05, p-10 to p-20)

| Need | Event Monitoring (ELF) event types | Key fields | Page |
|---|---|---|---|
| Inbound API usage and errors | REST API, SOAP API, Bulk API, Bulk API 2.0, Apex REST API, Apex SOAP API, API Total Usage | REST: CLIENT_IP, ENTITY_NAME, METHOD, REQUEST_STATUS, REQUEST_SIZE, RESPONSE_SIZE, ROWS_PROCESSED, RUN_TIME (ms), USER_ID | p-10, p-11 |
| Apex and outbound callouts | Apex Callout, Apex Execution, Apex Trigger, Apex Unexpected Exception, Aura Request, Concurrent Long-Running Apex Limit, Continuation Callout Summary, Named Credential, Visualforce Request | Apex Execution: EXEC_TIME, IS_LONG_RUNNING_REQUEST, NUMBER_SOQL_QUERIES, QUIDDITY (batch, bulk, future, rest, soap, ...), URI, USER_ID | p-12 to p-14 |
| Integration user logins | Login, Logout | API_TYPE, LOGIN_KEY (ties together all events in one session), SOURCE_IP, LOGIN_STATUS (LOGIN_NO_ERROR), TLS_PROTOCOL, USER_TYPE | p-15, p-16 |
| Salesforce Connect | External Cross-Org Callout, External Custom Apex Callout, External OData Callout | OData: ACTION, FILTER, STATUS, BYTES, ROWS_FETCHED, THROUGHPUT (rows per second), ENTITY, SELECT, TOTAL_MS | p-17, p-18 |
| Lightning Experience and mobile app UI | Lightning Error, Lightning Page View, Lightning Interaction, Lightning Performance | Page View: EFFECTIVE_PAGE_TIME, PAGE_URL, browser/OS/device, CLIENT_IP, USER_ID | p-19, p-20 |
| Custom LWC actions | Lightning Logger Event, via the Custom Component Instrumentation API | — | p-22, p-23 |

### Event Monitoring facts

| Fact | Page |
|---|---|
| The "Event Monitoring User" permission gives access to Event Log Files, Event Log Objects, Real-Time Events and Threat Detection | p-07 |
| Comes with Shield or the Event Monitoring add-on, in Enterprise, Performance and Unlimited editions | p-07 |
| Event Log Object framework: stores 30 days of data; any 15-day window can be queried through the API | p-07 |
| EventLogFile fields: LogDate, EventType, LogFile (CSV data), LogFileLength, LogFileFieldNames, LogFileFieldTypes. Event log file generation can be turned off in Setup | p-08 |
| The CSV columns differ by event type (for example Apex Callout vs. Login) | p-09 |

### Custom Component Instrumentation API (p-22, p-23)

- Turn on "Enable Lightning Logger Events" in Setup > Event Monitoring Settings.
- Works in Lightning web components only, not Aura.
- In the component, `import { log } from 'lightning/logger'` and call `log({...})`. The data shows up in Event Monitoring as the Lightning Logger Event log type.

### Real-Time Event Monitoring (p-25 to p-31)

| Fact | Page |
|---|---|
| Configure in Event Manager in Setup, or through the Metadata API | p-25 |
| Most stored events go into big objects, kept up to 6 months; a few go to standard objects. Stored events can be reported on with Report Builder | p-25 |
| External apps subscribe to the stream with the EMP Connector, a wrapper around CometD | p-25 |
| Not every real-time event supports all three of streaming, storage and policies | p-26 |
| Transaction Security needs Shield or the Event Monitoring add-on. Enable it on the Transaction Security Policies page, then build policies with Condition Builder or Apex | p-27, p-29 |
| When a policy fires it can allow, block, or require MFA (options depend on the event type). It can also send an email and/or in-app notification to a chosen user | p-28, p-31 |

### Real-time event support matrix (p-33 to p-42)

| Event | Storage | Streaming | Policy | Page |
|---|---|---|---|---|
| ApiAnomalyEvent | yes | yes | yes | p-33 |
| ApiEvent (read-only API calls: query, queryMore, count) | yes | yes | yes | p-33 |
| FileEvent (the stored version catches downloads; the streamed version catches previews, uploads and downloads from UI and API) | yes | yes | yes | p-33, p-36 |
| LoginEvent | yes | yes | yes | p-34 |
| SessionHijackingEvent | yes | yes | yes | p-34 |
| CredentialStuffingEvent | yes | yes | yes | p-34 |
| LightningUriEvent | yes | yes | no | p-37 |
| UriEvent (Classic) | yes | yes | no | p-37 |
| IdentityVerificationEvent | yes | no | no | p-39 |
| IdentityProviderEvent (SAML / OpenID Connect) | yes | no | no | p-39 |
| ConcurLongRunApexErrEvent | no | yes | no | p-41 |

Key fields of some of these events:
- **ApiEvent:** ApiType, ConnectedAppId, ElapsedTime (ms), EventUuid, Operation (Query, QueryAll, QueryMore), PolicyId, Query, Records, UserId (p-35).
- **FileEvent:** ContentSize, DocumentId, FileAction, FileName, FileType, SourceIp, UserId (p-36).
- **LightningUriEvent:** ConnectionType, DeviceModel, EffectivePageTime, Operation, PageUrl, RecordId (p-38).
- **IdentityVerificationEvent:** Activity, LoginKey, Latitude/Longitude, Policy, SourceIp, Status, VerificationMethod (p-40).
- **ConcurLongRunApexErrEvent:** CurrentValue, LimitValue, Quiddity, RequestUri, SessionKey, SourceIp, Username, UserId (p-42).

## 3. Questions to ask first

1. What must the report or alert show: errors, volumes, latency, which user or connected app?
2. What is being watched: inbound API calls, Apex callouts, Bulk jobs, Salesforce Connect, or the UI?
3. Is this a historical report (Event Log Files or Event Log Objects) or a near-real-time alert or action (Real-Time Events plus a policy)?
4. Does the real-time event you need support the mode you want? Check the matrix above.
5. Is Shield or the Event Monitoring add-on licensed, and is the Event Monitoring User permission assigned?
6. Where will the results appear: Report Builder on stored events, an external BI tool, or email/in-app notifications?

## 4. Eval scenarios

- An external system uses Bulk API 2.0 every day to query, update or delete thousands of records. The company wants a report on batch errors and failures, and wants to stay under the 24-hour batch limit → Retrieve Event Monitoring events of type BulkApi2 with a script and load them into a visualization tool. Use USER_ID, TIMESTAMP, OPERATION_TYPE, JOB_STATUS, RECORDS_FAILED and RECORDS_PROCESSED to report batches per user per day, job status, and failed vs. succeeded records (p-44, p-45).
- Salesforce Connect with an OData 4.0 adapter lets sales users manage orders in an external system. Department heads want to see user actions, query status, data size, which external objects were used, time per request and throughput → Use the ExternalODataCallout event type: BYTES, ENTITY, TOTAL_MS, THROUGHPUT, STATUS, ACTION and ROWS_FETCHED (p-46, p-47).
- An inbound REST integration; the architect wants to be notified of any request that takes more than 5 seconds → Enable storage on ApiEvent, which saves events to a big object that can be queried with Batch Apex or Bulk API. Then create a transaction security policy on ApiEvent with the condition ElapsedTime > 5000 ms, sending an email or in-app notification (p-48, p-49).

## 5. Overlap

- **performance-monitoring-needs-for-integration-requirements (E):** very high. It uses the same tools (EventLogFile, Real-Time Events, Event Manager) and adds page-load time (EPT), UI telemetry timing events and Event Studio. This deck goes further into event fields and transaction security policies.
- **Security decks (D), e.g. security-solution-for-inbound-and-outbound-integrations and identify-integration-security-authentication-authorization-requirements:** medium. They share transaction security policies, threat detection events (session hijacking, credential stuffing, API anomaly) and login monitoring. The monitoring skill's description should stay on observing and reporting, not on choosing authentication.
- **error-handling-for-integration-options (E):** low to medium. Tracking Bulk job failures and AsyncApexJob status serves the same "detect the failure" need, but from inside the integration rather than by watching the whole org.
- **identify-performance-needs-and-integration-solutions (C):** low. It may mention monitoring as a way to check performance needs.

## 6. Verdict

`standalone skill`, absorbing performance-monitoring-needs-for-integration-requirements. The agent sets up concrete things from it: storage and streaming in Event Manager, transaction security policies (Condition Builder or Apex), EventLogFile and Event Log Object queries, and `lightning/logger` instrumentation in LWCs.

## Outdated / verify

- The EMP Connector (p-25) is an older CometD sample. Pub/Sub API is now the recommended way to subscribe to real-time event streams.
- ApiEvent only covers read-only query calls (p-33). The "over 5 s inbound REST" scenario therefore only catches queries, not writes, and a skill should say so. To report on slow writes, use the REST API event log type (RUN_TIME) instead.
- The Bulk scenario (p-44) talks about "batches" for Bulk API 2.0, but 2.0 handles batching internally. The daily batch limit applies to Bulk API 1.0 batches; 2.0 has its own daily record limit. Check before quoting it.
- Retention: here, Event Log Objects keep 30 days with a 15-day query window and stored real-time events keep 6 months. The performance-monitoring deck says log files are kept 1 day by default, or 30 days at extra cost. Confirm current values before putting numbers in a skill.
