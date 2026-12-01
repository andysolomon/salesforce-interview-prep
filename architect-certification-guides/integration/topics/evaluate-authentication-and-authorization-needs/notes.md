# evaluate-authentication-and-authorization-needs

Deck: 45 pages. OCR good except diagrams (p-18, p-19, p-41, p-44 flow drawings, readable enough) and the p-11 table (checked against the image). p-26 is just logos (Chatter Desktop, Data Loader...).

## 1. Decision
- "Salesforce needs to call system X: how should the callout authenticate?" (Named Credential + External Credential, identity type, protocol)
- "App X needs to reach Salesforce data: which OAuth flow, and Connected App or External Client App, with which policies?"
- "Do we need certificates, and which kind (self-signed, CA-signed, mutual)?"

## 2. Decision rules

### Toolset overview (p-05)
| Tool | Direction | Job |
|---|---|---|
| Named Credential (+ External Credential) | Outbound (Salesforce calls out) | Holds endpoint URL + auth so callouts authenticate without code secrets |
| OAuth 2.0 | Mostly inbound | Token-based authorization of a client app |
| Connected App / External Client App | Inbound / SSO | The Salesforce-side registration of an external client (OAuth, SAML, OIDC) |
| Certificates and keys | Both | Prove the org's identity (signing, IdP, mTLS) |

### Named Credentials (p-07..p-11)
| Fact | Page |
|---|---|
| Legacy named credentials: URL + auth in one record; Salesforce says they will be deprecated; use the Winter '23 model instead | p-07 |
| A URL in a named credential removes the need for a Remote Site Setting | p-07 |
| Apex references only the API name: `callout:MyNamedCredential/path` | p-07, p-10 |
| Winter '23 model: auth moves to a reusable **External Credential**; custom headers; access granted via **permission sets** | p-09 |
| Admins need "Manage Named Credentials" (profile or perm set) to create/edit/delete named and external credentials | p-09 |
| Usable from Apex callouts, External Services, and Salesforce Connect external data sources (URL = `callout:...`) | p-10 |

Identity type -> when (p-08, p-11):
| Remote system's access model | Identity type | Deck example |
|---|---|---|
| No auth, public service | Anonymous | public currency exchange-rate API |
| One shared account for all org users | Named Principal | image-compression SaaS with one account; tasks run as a dedicated site admin |
| Each user has their own account / permissions in the remote system | Per User | back-end ordering system with per-user auth; expense system where each user has own username/password |

### OAuth basics (p-13..p-16)
| Token | Role |
|---|---|
| Authorization code | Short-lived; swapped for an access token (p-14) |
| Access token | Presented to the resource server; revocable; renewable via refresh token (p-14) |
| Refresh token | Only from some flows; gets a new access token; revocable (p-15) |
| ID token | User + issue date + client info (OIDC) (p-15) |
Scopes are attached to the connected app and bound what data the client can reach (p-16).

### OAuth flow by client type (p-17..p-19, p-40)
| Client | Flow (deck) |
|---|---|
| External web app on a server, acting for a user | Web Server (auth code exchanged for token) |
| Desktop / mobile / in-browser JS app | User-Agent (token returned directly) - deck's recommendation for mobile |
| Server-to-server, no user interaction | JWT Bearer |
| Scheduled machine job using just client id + secret | Client Credentials (cron-job example p-19) |

### Connected App controls (p-21..p-25)
| Control | Behaviour | Page |
|---|---|---|
| Protocols | SAML, OAuth, OpenID Connect | p-21 |
| Timeout value | Sets token/session expiry; falls back to the user's profile, then org Session Settings | p-22 |
| Block | Ends all sessions and blocks all users of the app | p-22 |
| Require MFA | For all users of the app | p-22 |
| Permitted Users | "All users may self-authorize" vs "Admin approved users are pre-authorized" (by profile/perm set, skips the consent prompt) | p-23 |
| IP restrictions | Several modes governing app access and refresh-token use by IP | p-23 |
| Refresh token policy | valid until revoked / expire if unused for N / expire after N / immediately invalid | p-23 |
Use cases: data access (OAuth), Salesforce as IdP for a service provider (SAML/OIDC), managing third-party app access, Salesforce as authorization server via OIDC dynamic client registration (p-24, p-25).

### External Client Apps (p-28, p-29)
| Fact | Page |
|---|---|
| Next generation of connected apps, built for distribution via 2GP managed packages | p-28 |
| Must turn on the "Opt In to External Client Apps" setting first (deck-era fact) | p-28 |
| Managed in External Client App Manager in Setup | p-28 |
| Viewing consumer key/secret needs the "View External Client App Consumer Secrets" permission | p-29 |
| A Salesforce DX project needs extra project-file configuration to build one | p-29 |

### Certificates (p-31..p-34)
| Fact | Page |
|---|---|
| Salesforce-generated certs with 2048- or 3072-bit keys expire after **1 year**; 4096-bit after **2 years** | p-31 |
| Used for authenticated SSL to external systems and when the org is an Identity Provider | p-31 |
| Self-signed: internal use, create any time | p-32 |
| CA-signed: generate a CSR in Salesforce, CA signs, upload back; more authoritative | p-32 |
| Mutual authentication cert: 2-way SSL; enable "Enforce SSL/TLS Mutual Authentication" on an **API Only** user; also enforced on API logins that create sessions; **Support must enable the org feature** before upload | p-33 |

| Need | Certificate choice (p-34) |
|---|---|
| Both sides must verify each other before exchanging sensitive data | Mutual auth cert in Salesforce + trusted CA-signed cert on the external system |
| Encrypt traffic inside a private test network for internal apps | Self-signed |

## 3. Questions to ask first
- Direction: is Salesforce calling out, or is something calling in (or a user doing SSO)?
- Is there a human user at authorization time? Once, or never?
- What kind of client: server web app, mobile/desktop/SPA, daemon/cron, IoT/CLI?
- Does the remote system authorize per user, with one shared account, or not at all?
- Which protocol does the remote system accept (OAuth, basic, AWS SigV4, JWT, API key)?
- Does policy demand mutual TLS / no impersonation? Is the data highly sensitive?
- Must the app be packaged and distributed to other orgs (-> External Client App)?
- Which users may use the app, from which IPs, with what session and refresh-token lifetime?

## 4. Eval scenarios
- Image-compression SaaS reached through one account -> Named Credential, Named Principal (p-11).
- Remote tasks on behalf of a dedicated site admin -> Named Principal (p-11).
- Back-end ordering system that authenticates each user -> Per User (p-11).
- Expense system where each rep has own username/password -> Per User (p-11).
- Public currency-rate service -> Anonymous (p-11).
- Cron job importing Salesforce data with consumer key/secret -> Client Credentials flow via connected app (p-19).
- Pharma sales reps, iOS mobile app with offline mode, log in once with Salesforce credentials, only sales reps may use it -> connected app + OAuth User-Agent flow (Mobile SDK), restrict via OAuth policies to rep profiles/perm sets (pre-authorized) (p-39..p-41).
- Same app records sensitive healthcare R&D data; CTO wants mutual authentication, no impersonation -> two-way SSL: mutual-auth cert in Salesforce, CA-signed cert in the mobile app (p-42..p-44).
- Mutual verification before sensitive data exchange -> mutual cert (SF) + CA-signed (external) (p-34).
- Encrypting a private test network -> self-signed (p-34).

## 5. Overlap
- Batch D `identify-integration-security-authentication-authorization-requirements`: very high. Same OAuth tokens, flows, connected app, certificates; that deck is the superset (adds SAML, OIDC, delegated auth, more flows).
- Batch D `security-solution-for-inbound-and-outbound-integrations`: medium (named credentials p-24..p-26 there, mutual TLS).
- Batch B `choosing-outbound-call-option-to-external-system` and Batch C `api-provider-and-consumer-design-considerations`: low-medium (both state a Named Credential is required for External Services).
- Existing skills: `integration-connectivity-generate` (builds Named/External Credentials), `integration-connectivity-connected-app-configure` (builds Connected/External Client Apps), `arc-sf-jwt-bearer` (JWT flow) - this topic is the decision layer above them.

## 6. Verdict
`merge into arc-sf-integration-auth` (with identify-integration-security-authentication-authorization-requirements) - same decision (which auth mechanism), and two skills here would collide.

## Outdated or doubtful in this deck
- User-Agent flow as the recommended mobile flow (p-40): current guidance is Web Server flow with PKCE (Mobile SDK does this); user-agent/implicit is blocked by default on newer orgs.
- "Opt In to External Client Apps" (p-28): ECAs have since become the default path, and new connected app creation has been restricted in recent releases; an agent should default to External Client Apps.
- Endpoints shown on login.salesforce.com: use My Domain URLs.
