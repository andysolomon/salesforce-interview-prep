# choosing-outbound-call-option-to-external-system

Source: `slides.pdf` in this folder, read via OCR, 30 pages. OCR clean.

## 1. Decision

- "Salesforce must call system X. Use External Services, an Apex REST callout, an Apex SOAP callout, or an outbound message?"
- "What setup does that option need before it works (spec, WSDL, Named Credential, remote site, permissions)?"
- "Can this be done declaratively?"

## 2. Decision rules

### Option selector (p-04, p-05, p-06)

| Option | Remote protocol | Build style | Sync/async | Prerequisites | Pick when |
|---|---|---|---|---|---|
| External Services | REST with OpenAPI 2.0 or 3.0 JSON spec (p-05, p-07) | Declarative (Flow actions); also Apex and Einstein bots (p-07, p-09) | Either, via Flow/Apex | Named Credential required; register via wizard (p-07, p-08) | REST service has a spec and you want no-code or low-code |
| Apex REST (HTTP) callout | Any HTTP/REST | Apex (Http, HttpRequest, HttpResponse) (p-11) | Sync or async (p-06) | Remote site setting or Named Credential as endpoint (p-12) | No OpenAPI spec, custom UI, fine control of headers/timeouts |
| Apex SOAP callout | SOAP with WSDL | Apex stubs generated from WSDL (p-13) | Sync or async | WSDL; generate classes via Setup "Generate from WSDL" or WSDL2Apex; remote site or Named Credential (p-13, p-14) | Remote exposes SOAP and code is acceptable |
| Outbound Messaging | SOAP listener built from SF-provided WSDL (p-16) | Declarative (flow action) | Async only (p-06) | "Send Outbound Messages" permission on the sending user (p-15) | Simple field push to a SOAP endpoint with no code; callback optional via session ID |

Where each can be invoked (p-06): sync or async Apex callouts from a Lightning component, Lightning page, Visualforce page, button or batch Apex; Apex triggers can only do async callouts; outbound messages fire from a flow.

Declarative-only requirement (p-29): External Services + Flow wins; Apex or LWC fail the "declarative" constraint; Experience Builder sites do not support iframes.

### External Services facts

| Fact | Page |
|---|---|
| Spec must be OpenAPI 2.0 or 3.0 in JSON | p-07 |
| Named Credential mandatory; storing auth data in a flow not supported; spec `securityDefinitions`/`security` sections not supported | p-07 |
| Spec can be given by relative/absolute URL, pasted text, or uploaded JSON file; validated at registration | p-08 |
| Generated Apex classes visible in Setup Apex Classes | p-09 |
| Every spec operation becomes a Flow action; Apex can call the registered service too | p-09 |
| Supported serialization media types: application/json, application/x-www-form-urlencoded, text/plain; others can be mapped to these | p-10 |
| Schema size up to 10,000,000 characters (10 MB) | p-10 |
| Allowed spec methods: GET, PATCH, PUT, POST, DELETE | p-10 |

### Apex REST callout facts

| Fact | Page |
|---|---|
| Methods supported: GET, POST, PUT, DELETE, TRACE, CONNECT, HEAD, OPTIONS (note: other deck lists PATCH too) | p-11 |
| HttpRequest sets method, headers, read/connection timeouts, redirects, body | p-12 |
| HttpResponse exposes status code, headers, body | p-12 |
| Endpoint authorized by remote site setting, or use a Named Credential as endpoint | p-12 |

### Apex SOAP callout facts

| Fact | Page |
|---|---|
| WSDL stored locally; consumed into stub and type classes | p-13 |
| Invoke by instantiating the stub and calling its methods | p-13 |
| Set HTTP headers via `inputHttpHeaders_x` / `outputHttpHeaders_x` on the stub (e.g. auth cookie) | p-14 |

### Outbound Messaging facts

| Fact | Page |
|---|---|
| One SOAP message carries up to 100 notifications; each has the object ID and a reference to the sObject data | p-15 |
| Sending user needs "Send Outbound Messages" permission (profile or permission set) | p-15 |
| "Send Session ID" lets the listener call back as that user | p-15 |
| WSDL on the outbound message detail page generates listener stubs | p-16 |
| Endpoint may require client certificates (two-way TLS) to verify Salesforce | p-16 |
| Status tracked on Setup > Outbound Messages | p-16 |

## 3. Questions to ask first

1. What does the remote system expose: REST with an OpenAPI 2.0/3.0 JSON spec, REST without spec, SOAP with WSDL?
2. Must the solution be declarative (no Apex)?
3. Does the caller need the response (sync) or not (async)?
4. What triggers it: record change, button/quick action, custom UI, Experience Cloud page, batch?
5. Authentication model of the remote system (drives the Named Credential / External Credential).
6. Does the remote system need to call back into Salesforce?
7. Is two-way TLS required?

## 4. Eval scenarios

- Project__c created in SF must create a project in PMS, which has a RESTful service → record-triggered flow with an External Services action; needs OpenAPI 2.0/3.0 JSON spec including the create operation and a Named Credential (p-20, p-21).
- HR clicks a button on Employee__c to send compensation data to EMS's SOAP service → quick action launching a flow that calls Apex SOAP callout; consume WSDL into stubs (Setup or WSDL2Apex); remote site setting; call stub methods (p-22, p-23).
- HR managers need a SF UI to list/create/update employees in EMS's REST service → LWC + Apex controller using Http/HttpRequest/HttpResponse with GET/POST/PUT; remote site setting (p-24, p-25).
- Team member role text added to Project record must reach PMS SOAP endpoint automatically → record-triggered flow outbound message; send as a specific user; optional session ID for callback; download WSDL for listener; track status in Setup (p-26, p-27).
- Experience Builder site users must update employee details in EMS declaratively → Flow component on the site page invoking an External Services action; not iframes (unsupported), not Apex/LWC (not declarative) (p-28, p-29).

## 5. Overlap

- **identify-integration-pattern** and **define-components** (batch B): high; these are the Request/Reply and Fire/Forget solution options with more setup detail.
- **identify-tradeoffs** (batch B): medium; callout limits (timeouts, response size, 100 callouts) bear on this choice.
- **security-solution-for-inbound-and-outbound-integrations** (batch D): medium; Named Credentials, remote site settings, two-way TLS, session ID callback.
- **error-handling-for-integration-options** (batch E): low to medium; outbound message retry/status.
- Existing sf-skill `integration-connectivity-generate` builds all four of these options; this topic is the choice in front of it.

## 6. Verdict

**merge into arc-sf-integration-pattern** (as `references/outbound-options.md`) — it is the detailed branch of the Remote Process Invocation decision, and a separate skill would have a near-identical description.

Outdated in deck: remote site settings presented as the default (Named Credentials, now External Credential + Named Credential, are the recommended path); Visualforce invocation; the REST method list on p-11 omits PATCH (p-13 of define-components includes it).
