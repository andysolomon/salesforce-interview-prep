# security-solution-for-inbound-and-outbound-integrations

Deck: 45 pages. OCR good; architecture diagrams (p-05, p-07, p-16, p-31) partly scrambled but labels survive. p-36/p-37 encryption tables lost their tick marks; transcribed from the images.

## 1. Decision
- "Harden this inbound integration (external system -> Salesforce): integration user, license, profile, network/session limits, data access."
- "Harden this outbound integration (Salesforce -> external): transport (mTLS, firewall, IP allowlist, private link), message integrity, where the credentials and secrets live."
- "Can this tool carry encrypted-at-rest data? How do we satisfy a WS-Security requirement?"

## 2. Decision rules

### Security layers (p-04, p-05)
Authentication, network, session, data (inbound); 2-way SSL, encryption, IP allowlist, proxies (outbound).

### Inbound: the integration user (p-08..p-11)
| Layer | Control | Page |
|---|---|---|
| Authentication | API login with username/password also needs the **security token** (reset whenever the password resets) | p-08 |
| Authentication | Prefer a Connected App (OAuth, SAML, OIDC); MFA available | p-08 |
| Licence/profile | **Salesforce Integration** user licence + **Minimum Access - API Only Integrations** profile for API-only users; "API Only User" permission; (Lightning Platform licence also possible) | p-08, p-09 |
| Network | Login hours; login IP ranges | p-10 |
| Session | HTTPS enforced; validate login IP on every request; timeout logout; clickjack and CSRF protection | p-10 |
| Data | Object (CRUD), record (sharing), and field (FLS) security on the integration user via profile, perm sets, sharing rules | p-11 |

### Inbound: API-specific facts (p-12..p-14)
| API | Fact | Page |
|---|---|---|
| SOAP API | Must log in first to get sessionId + serverUrl; cache and reuse the session; TLS ciphers need >= **128-bit** keys; **SOAP API login() to be retired Summer '27** | p-12 |
| REST API | Requires OAuth (Connected App); can also use a session ID from SOAP login or from an outbound message; cache/reuse token | p-13 |
| Apex REST / Apex SOAP web services, Bulk API 2.0 | OAuth recommended; Bulk API 2.0 suits operations over **2,000 records** | p-14 |

### Outbound: per mechanism (p-16..p-22)
| Mechanism | Security controls | Page |
|---|---|---|
| Apex SOAP / HTTP callouts | One-way TLS by default; two-way (mutual) TLS with self-signed or CA-signed certs; remote firewall | p-17 |
| Apex callouts - integrity | `Crypto.generateDigest()` one-way hash (MD5, SHA1, SHA-256, SHA-512 = strongest) for tamper check; `Crypto.sign()` digital signature with sender's private key for authenticity/non-repudiation | p-18 |
| Outbound Messaging | One-way or two-way TLS; remote firewall; **allowlist Salesforce IP ranges** at the remote server/firewall | p-19 |
| Platform Events | Subscriber must authenticate to the Streaming API and have **Read** on the event object | p-20 |
| Change Data Capture | **Ignores sharing** (events for all records), **respects FLS** (inaccessible fields stripped); events kept on the bus up to **3 days**; for Shield-encrypted fields create an **event bus tenant secret** (Key Management) and enable event bus encryption in Encryption Policy; payload then encrypted with that key | p-21, p-22 |

### Credentials and secrets (p-24..p-30)
| Fact | Page |
|---|---|
| Named credentials suit simple schemes (username/password, OAuth 2.0); remove secrets from Apex; change endpoint/key in one place | p-24 |
| `OutboundNetworkConnection` on a named credential routes callouts over a private connection | p-24 |
| Only admins and users with View/Modify All Data can see named credential configuration | p-24 |
| Legacy named credentials to be deprecated; use Winter '23 named + external credentials | p-24, p-25 |
| Named/External Credentials can be created via Connect API (incl. from Apex) as well as Setup | p-25 |
| External Credential protocols: OAuth, AWS Signature Version 4, JWT, Custom, No Authentication | p-25 |
| Custom profiles/perm sets need access to the **User External Credentials** object to make authenticated callouts (standard ones already have it) | p-25 |
| One external credential can back many named credentials and perm sets; supports custom headers; principals can map to OAuth scopes | p-26 |
| Managed packages hide secrets: code obfuscated, namespace isolation, push upgrades, unlock protected custom settings / protected custom metadata | p-27 |

Secret storage choice (p-28..p-30):
| Situation | Use |
|---|---|
| Secret for a callout endpoint | Named + External Credential (default) |
| Packaged secret, changes often, must apply at once, or needs per-profile / per-user values | Protected custom setting in a managed package |
| Packaged secret, same everywhere, must move between environments by deployment, no post-install step | Protected (managed) custom metadata type |
| Never | Public custom settings (exposed via Enterprise WSDL) or Public/local visibility for secrets |

### Network, transport and encryption options (p-31..p-34)
| Need | Option | Page |
|---|---|---|
| Hide client identity | Forward proxy | p-31 |
| Hide server identity | Reverse proxy | p-31 |
| Encrypt data at rest in Salesforce | Shield Platform Encryption | p-32 |
| Encrypt/sign data in transit beyond TLS | Apex Crypto | p-32 |
| Encrypt before data reaches Salesforce, keys on-prem | Commercial encryption gateway (deck names CipherCloud, IBM DataPower, CA) | p-32 |
| Remote SOAP service demands WS-Security (Apex callouts don't support it) | 1st: security/XML gateway injects WS-Security (IBM WebSeal/DataPower, Layer7, TIBCO); 2nd: transport-level security with two-way TLS + IP restrictions, no password; last resort (not recommended): hand-add WS-Security headers to WSDL2Apex code | p-33, p-44 |
| Private traffic to/from AWS VPC, both directions | Private Connect over AWS PrivateLink; inbound via standard APIs, outbound via Apex callouts, External Objects, External Services | p-34 |

### Encrypted-at-rest support by integration tool (p-36, p-37)
Inbound (external -> Salesforce):
| Tool | Auth | Works with encrypted-at-rest data |
|---|---|---|
| Salesforce Connect (OData 2.0/4.0/4.01) | multiple | No - external object fields can't be encrypted |
| Salesforce Connect (custom Apex adapter) | multiple | No - same reason |
| Platform Events | OAuth | Yes |
| Apex REST/SOAP web services | multiple | Yes |
| Standard APIs | multiple | Yes |

Outbound (Salesforce -> external):
| Tool | Auth | Works with encrypted-at-rest data |
|---|---|---|
| Change Data Capture | OAuth | Yes |
| External Services | Named Credentials | No |
| Salesforce Connect (OData) | Named Credentials | No (external objects) |
| Salesforce Connect (custom Apex adapter) | multiple | No (external objects) |
| Apex Actions | multiple | Yes |
| Generic Events | OAuth | No |
| Outbound Messages | Two-way TLS | Yes |
| Platform Events | OAuth | Yes |
| PushTopic | OAuth | No |
| Custom Apex | multiple | Yes |

## 3. Questions to ask first
- Direction(s), and which mechanism (REST/SOAP/Bulk/Apex service inbound; callout/outbound message/events/CDC outbound)?
- What may the integration see and do (objects, records, fields)? Is Salesforce the master?
- Fixed source IPs? Fixed operating hours?
- Does the remote side require mTLS, WS-Security, IP allowlisting, private networking (AWS?)?
- Which fields are Shield-encrypted or classified Restricted/HIPAA/PCI (see data classification reference)?
- Where do secrets live today; is this a managed package going to many orgs?
- Is CDC used on objects whose records some subscribers must not see (sharing is ignored)?

## 4. Eval scenarios
- Events company pulls Accounts/Contacts via the partner's custom Apex REST API; their policy mandates OAuth 2.0 -> Connected App (OAuth) authorizing the remote client; REST requires OAuth anyway (p-39, p-40).
- Third-party reseller reads course data over SOAP API; admin must stop it reading anything else -> dedicated integration user, tight profile/perm sets + sharing model; plus login-hour and IP restrictions and per-request session IP validation (p-41, p-42).
- Logistics org consumes a SOAP shipping service via WSDL2Apex; WS-Security unsupported, fails policy -> commercial security/XML gateway to inject WS-Security, or two-way TLS + IP restrictions at the transport layer (p-43, p-44).
- (derived p-21/p-22) CDC on Shield-encrypted fields -> create event bus tenant secret and enable event bus encryption; remember CDC ignores sharing.
- (derived p-36/p-37) Need encrypted fields shown through an external-system view -> Salesforce Connect can't encrypt external object fields; choose another tool.
- (derived p-30) Packaged API key that rotates monthly and differs per profile -> protected custom setting; one fixed key deployed across sandboxes -> protected custom metadata.

## 5. Overlap
- Batch D `evaluate-authentication-and-authorization-needs`: medium (named credentials, mutual TLS).
- Batch D `identify-integration-security-...`: medium (connected apps, MFA, session security).
- Batch D `classify-integration-data-...`: medium (classification decides which of these controls are required).
- Batch C `determine-standards-components-techniques-and-security-mechanisms`: medium (its p-27 covers TLS/SOAP signing/Basic vs OAuth).
- Batch B `choosing-outbound-call-option-to-external-system`, `specify-salesforce-apis-...`: low (same mechanisms, chosen for function not security).
- Batch E error-handling topics: none.

## 6. Verdict
`standalone skill` as `arc-sf-integration-security` (hardening, transport, secrets, encryption compatibility), loading the data-classification reference; the auth-mechanism parts (connected app, OAuth) defer to `arc-sf-integration-auth`.

## Outdated or doubtful in this deck
- PushTopic and Generic Events (p-37) are legacy streaming; Salesforce steers to Platform Events/CDC via Pub/Sub API.
- MD5 and SHA1 listed as digest options without warning; treat as unsafe; Apex also supports SHA3 now.
- "Security token with username/password" assumes username-password login, which is blocked by default in newer orgs.
- Encryption gateway vendor names (CipherCloud, CA) are dated.
- "Whitelist" wording; Salesforce IP ranges change, so allowlists need maintenance (or use mTLS).
