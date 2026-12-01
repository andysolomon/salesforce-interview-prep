# identify-integration-security-authentication-authorization-requirements

Deck: 83 pages. OCR good for text; flow diagrams (p-48..p-57) are partly scrambled but the captions survive. p-58 summary table OCR lost its tick marks; transcribed from the image.

## 1. Decision
- "Given this use case, which authentication/authorization mechanism: OAuth flow (which one), SAML SSO (who is IdP/SP, SP- or IdP-initiated), OpenID Connect / social sign-on, delegated authentication, or headless identity?"
- "What baseline org security (MFA, session, IP, Health Check, Shield) does this integration need?"

## 2. Decision rules

### Vocabulary (p-06, p-62)
Authentication = proving who the user is; authorization = what they may do; authentication always comes first (p-62). OAuth 2.0 = authorization; OpenID Connect = identity layer on top of OAuth (p-61). SAML = XML assertions for SSO (p-21).

### Baseline org security (p-08..p-11)
| Control | Purpose |
|---|---|
| MFA | Contractually required for every user, direct or SSO login; on by default for direct logins in new production orgs; disabling it triggers non-compliance in-app messages; SSO users can satisfy it via the IdP's MFA or Salesforce's free MFA (p-11) |
| Trusted IP ranges | No login challenge inside the range (p-08) |
| Session settings | Timeout, IP ranges, session security levels by auth method (p-08) |
| External URL redirect protection | Block or warn on untrusted redirects (p-09) |
| Health Check | Finds weak security settings (p-09) |
| Auditing | Login history, field history, Setup Audit Trail (p-09) |
| Shield | Platform Encryption + Event Monitoring + Field Audit Trail (p-10) |

### Certificates / TLS (p-13..p-16)
| Fact | Page |
|---|---|
| API client certificates are used by outbound messages, AJAX proxy, and delegated-authentication HTTPS callouts | p-13 |
| Types: self-signed, CA-signed (more authoritative), mutual authentication (both sides prove identity; TLS mutual auth can be enforced) | p-14 |
| TLS supersedes SSL (PRF-derived master secret, HMAC); SSL is obsolete - use TLS | p-15 |
| One-way: client checks server cert. Two-way: server also checks client cert; two-way is the stronger option | p-16 |

### SSO protocol choice
| Requirement | Mechanism | Page |
|---|---|---|
| Users log in once to Salesforce + other apps, enterprise IdP or Salesforce as IdP | SAML 2.0 or OpenID Connect SSO | p-23, p-24 |
| Third-party app must trust Salesforce to authenticate users | Connected app with Salesforce as IdP (SAML, or OIDC if the app takes ID tokens) | p-27, p-33 |
| Log in with Google/Facebook/Apple/Amazon/PayPal accounts | Auth Provider (OpenID Connect) = social sign-on; register app at the provider (callback domain = Salesforce), then create Auth Provider with key, secret, endpoints | p-18, p-63, p-70 |
| Salesforce must check passwords against an on-prem directory (e.g. LDAP) | Delegated Authentication: Salesforce sends credentials to the customer's Delegated Authentication Service web service, which returns true/false; enabled per profile; users still log in to each app separately (vs SSO) | p-65..p-67 |
| Customer/partner Experience Cloud logins | Default username/password; or SAML, Auth Providers, OAuth; Login Discovery for self-registration | p-69, p-70 |
| Branded login inside a third-party/off-platform app | Headless Identity APIs (login, forgot password, passwordless, guest UVID tracking); reCAPTCHA Enterprise supported | p-71, p-72 |

SAML details:
| Fact | Page |
|---|---|
| Roles: user, IdP (issues assertion), SP (consumes assertion) | p-30 |
| Assertion carries IdP name + signature, SP entity ID, and subject = Salesforce username or **Federation ID** | p-32 |
| Salesforce can be SP, IdP, or both | p-33 |
| SP-initiated: user hits Salesforce, redirected to IdP, assertion comes back. IdP-initiated: user starts at IdP, no SAML request needed, response sent straight to SP | p-34, p-35, p-79 |
| Just-in-Time provisioning creates/updates the user on first SSO login; enable "User Provisioning Enabled" in SSO settings; standard (assertion attributes) or custom (Apex `Auth.SamlJitHandler`) | p-36, p-37 |
| SSO registration handlers can be built in Flow Builder, no Apex required | p-24 |

### OAuth flows (p-46..p-57)
| Flow | Use when | Notes | Page |
|---|---|---|---|
| Web Server | External web app on a server acting for a user | auth code + client secret; returns refresh token | p-48, p-77 |
| User-Agent | Mobile/desktop/in-browser JS app | token returned to client directly; Mobile SDK | p-49 |
| JWT Bearer | Server-to-server, no interactive login | JWT signed with a cert, checked for audience, issuer, validity, subject; needs **prior approval** (admin pre-authorizes users, or self-authorize allowed); recommended for integration users and named credentials | p-50, p-75 |
| Device | IoT devices, command-line apps | user code + verification URL entered on another device | p-51 |
| SAML Bearer Assertion | Reuse a prior SAML assertion to get an OAuth token | connected app certificate validated | p-52 |
| SAML Assertion | Orgs already using SAML; **no connected app required** | | p-53 |
| Username-Password | Only when strictly necessary; app stores user credentials | no refresh token; credentials travel | p-54 |
| Client Credentials | Machine-to-machine with consumer key + secret | Salesforce says prefer this over Username-Password (more secure) | p-55, p-81 |
| Refresh Token | Renew tokens from Web Server / User-Agent flows | refresh token rotation makes each refresh token single-use | p-56 |
| Token Exchange | Central external IdP + microservices; swap external tokens for Salesforce tokens | Apex token exchange handler validates and maps to a user | p-57 |

OAuth flows summary as shown on the slide (p-58):
| | Web Server | User-Agent | JWT Bearer | UN/PW | Refresh Token |
|---|---|---|---|---|---|
| Token request method | POST | GET | POST | POST | POST |
| grant_type | authorization_code | (implicit) | jwt-bearer | password | refresh_token |
| Uses client secret | yes | no | yes (slide; see note) | yes | yes |
| Returns refresh token | yes | yes | no | no | no |
| User must authorize | yes | yes | no | yes | no |

Endpoints (p-44, p-60): `/services/oauth2/authorize`, `/services/oauth2/token`, `/services/oauth2/revoke`, `/services/oauth2/userinfo` (shown on login.salesforce.com). Access tokens are bearer tokens with an expiry (p-42). Consumer key = client ID, consumer secret = client secret (p-43). Connected app access can be limited by profile and by a scheduled refresh-token policy (p-28).

## 3. Questions to ask first
- Who is the principal: an interactive user, a named integration user, or a device?
- Where does the client run (server, browser, phone, IoT/CLI, cron)? Can it keep a secret or a private key?
- Is there an existing corporate IdP? Does it speak SAML or OIDC? Who must be IdP vs SP?
- Must users be auto-created on first login (JIT)?
- Are passwords mastered in an on-prem directory that must stay the source of truth (delegated auth)?
- External (Experience Cloud) users? Social login? Branded off-platform login (headless)?
- Is MFA handled by the IdP or Salesforce?
- Any token-lifetime, refresh-rotation, IP or revocation requirements?

## 4. Eval scenarios
- Web app archives Salesforce data to cloud storage on a schedule, started by the app, no manual login -> OAuth JWT Bearer via connected app with prior approval (p-74, p-75).
- Partner sales team must see Salesforce customers inside their own custom CRM -> connected app + OAuth Web Server flow; user logs in once, token reused (p-76, p-77).
- Salesforce users open a SAML-only image service from Salesforce without logging in again -> SAML SSO, Salesforce = IdP, image service = SP, IdP-initiated (no SAML request) (p-78, p-79).
- Accounting system needs constantly fresh Salesforce data instead of weekly Data Loader exports -> connected app + Client Credentials flow, daily import job (p-80, p-81).
- (derived p-51) Smart device or CLI without a browser -> Device flow.
- (derived p-57) Microservice estate with central IdP tokens -> Token Exchange flow + handler.
- (derived p-65..p-67) Passwords must be checked against on-prem LDAP -> Delegated Authentication.

## 5. Overlap
- Batch D `evaluate-authentication-and-authorization-needs`: very high; this deck is the superset on inbound auth/SSO, that one adds outbound named-credential identity types.
- Batch D `security-solution-for-inbound-and-outbound-integrations`: medium (integration user hardening, MFA, mTLS).
- Batch C `determine-standards-components-techniques-and-security-mechanisms`: medium (its p-04, p-12, p-13, p-27, p-32, p-38 repeat "OAuth trust required for each API" and Basic/OAuth/TLS/SOAP signing).
- Existing skills: `integration-connectivity-connected-app-configure` and `arc-sf-jwt-bearer` do the build.

## 6. Verdict
`merge into arc-sf-integration-auth` (with evaluate-authentication-and-authorization-needs) - one decision: pick the auth mechanism and flow; this deck supplies the flow and SSO tables.

## Outdated or doubtful in this deck
- p-58 table: JWT Bearer marked as using the client secret; the flow actually authenticates with a certificate-signed JWT, no secret. Username-Password marked "user must authorize" and Refresh Token "uses secret" are also arguable (secret optional for refresh with public clients). Do not copy the table into a skill as-is.
- User-Agent (implicit) for mobile and Username-Password: both blocked by default in newer orgs; prefer Web Server + PKCE for mobile/SPA and Client Credentials or JWT for machines.
- Social sign-on providers listed as "OpenID" (Amazon, PayPal) reflect older Auth Provider types.
- Endpoints on login.salesforce.com rather than My Domain.
