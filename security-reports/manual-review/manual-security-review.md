# OWASP Juice Shop Manual Security Review

## 1. Executive summary

This source-code review covers the eight requested security areas for `reference/juice-shop/`. It uses the Phase 2 requirements in `threat-model/security-requirements.md` and the STRIDE scenarios in `threat-model/stride-threat-model.md` as traceability inputs. No application instance was started, no endpoint was exercised, no scanner was run, and no source file was changed.

The application contains meaningful security controls: signed JWTs, route-level JWT and selected role checks, server-derived user IDs on several user-owned resources, masking of payment-card numbers, TOTP and WebAuthn verification, profile-image type detection, selected rate limits, request logging, and Prometheus metrics.

The review also found source-supported issues needing priority attention. Confirmed source-code issues include direct string interpolation into the login SQL query, MD5 password hashing, a hard-coded JWT private key, globally permissive CORS configuration, and unauthenticated `/metrics` registration. Juice Shop is deliberately insecure for training, so these observations should not be treated as production findings without confirming the intended deployment context. They are nevertheless direct implementation facts.

## 2. Scope and methodology

### Scope

- **Reviewed:** TypeScript backend, selected Angular authentication/session code, model definitions, default configuration, and relevant Phase 2 documents.
- **Review areas:** input validation, authentication, authorization, session management, error handling, security configuration, sensitive-data protection, and security logging.
- **Excluded:** dynamic testing, penetration testing, exploitation, automated scanning, dependency-vulnerability validation, environment/host/CI review, and source modification.

### Classification legend

| Classification | Meaning in this report |
|---|---|
| Verified security control | A protective behavior was directly observed in source. Its runtime effectiveness was not tested. |
| Potential weakness requiring validation | Source suggests a security gap or design concern, but impact/effective exploitability depends on behavior or deployment not tested here. |
| Confirmed issue supported by evidence | Source directly demonstrates the insecure implementation or exposed configuration. This does not claim live exploitation occurred. |
| Not applicable | The control does not apply to the reviewed feature. |
| Unable to determine | Source inspection cannot establish the answer. |

### Requirement and threat traceability

The review maps observations to Phase 2 requirements SR-01 through SR-18 and threat scenarios T-01 through T-15. The highest-priority mappings are: authentication/session controls (SR-01, SR-02, SR-10; T-01, T-02), authorization/ownership (SR-03, SR-04; T-03, T-04), input-to-sink controls (SR-06; T-09), data protection (SR-09, SR-16; T-06, T-15), and operational configuration (SR-14, SR-18; T-13).

Unless a path begins with `reference/juice-shop/`, source paths and line numbers are relative to `reference/juice-shop/`.

## 3. Review summary

| ID | Area | Classification | Summary | Requirements / threats |
|---|---|---|---|---|
| IV-01 | Input validation | Confirmed issue supported by evidence | Login interpolates request data into a SQL string. | SR-06; T-09 |
| IV-02 | Input validation | Potential weakness requiring validation | General upload type check reads the filename extension and does not reject the file. | SR-06, SR-07; T-07, T-09 |
| AU-01 | Authentication | Verified security control | Login issues RS256 JWTs; TOTP verifies a signed temporary token and code. | SR-01, SR-02, SR-10; T-01, T-02 |
| AU-02 | Authentication | Confirmed issue supported by evidence | User password setter uses MD5 without a per-password salt/work factor. | SR-01; T-02, T-15 |
| AU-03 | Authentication | Potential weakness requiring validation | Password login/registration abuse controls are not visible beside targeted reset/2FA rate limits. | SR-01, SR-11; T-02, T-10 |
| AZ-01 | Authorization | Verified security control | Several sensitive routes use JWT middleware, server-derived user IDs, role middleware, and ownership-scoped queries. | SR-03, SR-04; T-03, T-04 |
| AZ-02 | Authorization | Potential weakness requiring validation | Generated REST resource authorization is method/path-specific; a product create route has authentication but no visible role middleware. | SR-03; T-03 |
| AZ-03 | Authorization | Potential weakness requiring validation | Basket-item update looks up by item ID before the generic resource handler; ownership enforcement needs endpoint-level validation. | SR-04; T-04, T-05 |
| SM-01 | Session management | Verified security control | JWTs use RS256 and six-hour expiry; protected routes validate JWTs. | SR-02; T-01 |
| SM-02 | Session management | Potential weakness requiring validation | Token is written to local storage and a client-created cookie; explicit cookie security attributes are not supplied at the call site. | SR-02, SR-18; T-01 |
| EH-01 | Error handling | Verified security control | Async handler wrappers and localized generic errors appear on selected flows. | SR-01, SR-06; T-02, T-09 |
| EH-02 | Error handling | Potential weakness requiring validation | The app installs `errorhandler()` without source-visible environment gating; output behavior needs runtime review. | SR-06, SR-18; T-06, T-13 |
| SC-01 | Security configuration | Confirmed issue supported by evidence | CORS is configured for all origins with default middleware options. | SR-18; T-13 |
| SC-02 | Security configuration | Verified security control | Disables `X-Powered-By`, sets no-sniff/frame options and a payment permissions policy. | SR-18; T-01, T-13 |
| SC-03 | Security configuration | Confirmed issue supported by evidence | `/metrics` is registered without authentication middleware. | SR-14; T-13 |
| SDP-01 | Sensitive data | Confirmed issue supported by evidence | JWT private key is embedded in source and a fixed HMAC secret is also present. | SR-16; T-01, T-15 |
| SDP-02 | Sensitive data | Verified security control | Card responses are scoped to derived user ID and mask all but the final four digits. | SR-04, SR-09; T-04, T-06 |
| SDP-03 | Sensitive data | Potential weakness requiring validation | Data export aggregates sensitive data; it relies on middleware-derived `UserId` but no re-authentication or export-specific audit event is visible. | SR-09, SR-15; T-06, T-14 |
| SL-01 | Security logging | Verified security control | Morgan logs requests to daily rotating files; Prometheus metrics are collected. | SR-14, SR-15; T-10, T-14 |
| SL-02 | Security logging | Potential weakness requiring validation | Structured, tamper-resistant audit records for sensitive actions are not evident in the reviewed handlers. | SR-15; T-14 |

## 4. Input validation

**Relevant files:** `routes/login.ts`, `server.ts`, `routes/fileUpload.ts`, `routes/profileImageFileUpload.ts`, `routes/profileImageUrlUpload.ts`, `routes/chat.ts`, `models/user.ts`.

Input validation means checking type, format, size, structure, and allowed values before input reaches a database, file system, interpreter, or external service.

| ID | Classification | Implementation, evidence, and why it matters | Recommendation |
|---|---|---|---|
| IV-01 | Confirmed issue supported by evidence | `routes/login.ts:34` constructs SQL using a template string containing `req.body.email` and the request-derived password hash. This is direct string concatenation at a database query sink. If input changes SQL syntax, the authentication query’s intended meaning changes; this maps to T-09. | Replace raw interpolation with a parameterized Sequelize query or `UserModel.findOne` with a structured `where` clause. Validate email type/length before querying. Add regression tests that prove input is data, never query syntax. |
| IV-02 | Potential weakness requiring validation | `routes/fileUpload.ts:62-68` derives a file type from `originalname`, calls challenge-tracking code, then always calls `next()`. This function does not itself reject a disallowed extension. The ZIP/XML/YAML handlers subsequently parse content when enabled (`lines 27-52`, `71-134`). Filename extensions are attacker-controlled metadata and are not reliable content validation. | Enforce a server-side allowlist that rejects unwanted inputs before parser invocation. Validate magic bytes/content with a format-aware parser; set archive file-count/uncompressed-size/path limits; remove dynamic parsing routes not needed for the deployment. |
| IV-03 | Verified security control | The profile-image-file handler inspects uploaded bytes with `file-type` and rejects non-image MIME values at `routes/profileImageFileUpload.ts:23-32`. Memory upload is limited to 200,000 bytes in `server.ts:732`. | Keep byte-based validation and size limits. Store content outside a browser-served directory and set safe response headers when serving user content (SR-07). |
| IV-04 | Potential weakness requiring validation | `routes/profileImageUrlUpload.ts:18-30` accepts `imageUrl` and passes it to `fetch()` without a visible scheme, host, IP-address, redirect, timeout, or response-size allowlist. This is the source path behind T-08. The login check restricts the caller but does not define where the server may connect. | Parse URL with a strict allowlist. Resolve DNS and block loopback/private/link-local destinations; enforce HTTPS where appropriate, redirect and byte limits, timeout, egress filtering, and content validation before persistence (SR-08). |
| IV-05 | Verified security control | Chat tool parameters use Zod schemas, such as `z.object({ query: z.string() })` in `routes/chat.ts:118-123`. Product lookup uses Sequelize model queries with requested attributes at `lines 124-139`. | Continue schema validation at every tool boundary. Add request-level validation for the incoming chat message array before it is forwarded to the provider; tool schemas alone do not validate the whole external request (SR-06, SR-13). |
| IV-06 | Verified security control | The User model sanitizes `username` and (when the challenge condition is not enabled) `email` before storage in `models/user.ts:44-68`. File-name sanitization is used for disk-upload names in `server.ts:748-755`. | Use context-specific output encoding as the primary XSS protection. Do not use HTML sanitization as a substitute for strict business-field validation or database parameterization. |

## 5. Authentication

**Relevant files:** `routes/login.ts`, `lib/insecurity.ts`, `models/user.ts`, `routes/2fa.ts`, `routes/passkey.ts`, `server.ts`.

Authentication establishes who the user is. It is different from authorization, which decides what that identified user may do.

| ID | Classification | Implementation, evidence, and why it matters | Recommendation |
|---|---|---|---|
| AU-01 | Verified security control | After a successful login, the server creates a basket if needed, signs a JWT and returns it at `routes/login.ts:19-29`. `lib/insecurity.ts:52-55` signs with RS256 and a six-hour expiry. TOTP verification checks a signed temporary token’s type and verifies a TOTP code at `routes/2fa.ts:16-50`. Passkey registration/authentication verifies ceremony challenge, origin and RP ID at `routes/passkey.ts:106-151` and `180-223`. | Preserve the separation of password, TOTP and WebAuthn checks. Require strong user verification for passkeys where business risk warrants it; keep authentication-factor security tests (SR-10). |
| AU-02 | Confirmed issue supported by evidence | `lib/insecurity.ts:41` returns an MD5 digest, and `models/user.ts:70-75` stores that result as the password value. MD5 is fast and no per-password salt or adaptive work factor appears in the reviewed code. This is a direct mismatch with SR-01. | Migrate new passwords to an adaptive, salted password hash such as Argon2id, bcrypt, or scrypt using current recommended parameters. Use a migration-on-login plan for existing records and never log passwords or hashes. |
| AU-03 | Potential weakness requiring validation | `server.ts:373-377` adds a 5-minute/100-request limiter for reset password. `server.ts:488-505` adds rate limits around 2FA verify/setup/disable. Equivalent visible middleware is not registered around `/rest/user/login` (`line 633`) or `/api/Users` registration (`line 438`). Absence in this registration file is not proof that no upstream control exists. | Implement documented per-account and per-source login/registration abuse controls, safe progressive delays and alerting. Validate behavior behind any proxy before trusting forwarded client-IP headers (SR-01, SR-11). |
| AU-04 | Verified security control | 2FA setup and disabling require an authenticated server-side user and verify the current password before updating the TOTP secret (`routes/2fa.ts:97-135` and subsequent disable handler). | Retain recent re-authentication for factor changes. Protect the TOTP secret at rest and add audit events for enroll/disable activity (SR-10, SR-15). |
| AU-05 | Potential weakness requiring validation | Passkey registration and authentication call WebAuthn verification with `requireUserVerification: false` at `routes/passkey.ts:122-129` and `196-208`, while option generation expresses user verification as `preferred` (`line 94`). The appropriate assurance level depends on the feature and deployment policy. | Set the policy explicitly. Require user verification for sensitive flows where the relying party needs a user-presence/verification guarantee, and document justified exceptions (SR-10). |

## 6. Authorization

**Relevant files:** `server.ts`, `lib/insecurity.ts`, `routes/address.ts`, `routes/payment.ts`, `routes/basketItems.ts`, `routes/dataExport.ts`, `frontend/src/app/app.guard.ts`.

Authorization answers “is this authenticated identity permitted to perform this specific action on this specific object?”

| ID | Classification | Implementation, evidence, and why it matters | Recommendation |
|---|---|---|---|
| AZ-01 | Verified security control | `server.ts:386-482` attaches `isAuthorized()` and/or `appendUserId()` to several basket, user, card, address, privacy and other paths. `appendUserId()` overwrites `req.body.UserId` from authenticated state in `lib/insecurity.ts:175-183`. Address handlers query by both record ID and `UserId` (`routes/address.ts:9-34`); card handlers do the same and mask returned number data (`routes/payment.ts:18-76`). Accounting routes use `isAccounting()` at `server.ts:461` and `662-663`; the role check returns 403 unless a verified token has `accounting` role (`lib/insecurity.ts:154-162`). | Keep identity derivation server-side and ownership predicates close to every query. Maintain an authorization matrix that names role, action, endpoint/method and resource-ownership rule (SR-03, SR-04). |
| AZ-02 | Potential weakness requiring validation | Generated REST resources are registered from the `autoModels` list through `finale.resource()` in `server.ts:514-563`. Individual middleware is registered above it. For example, product creation is gated by `isAuthorized()` at `line 399`, without a visible role-specific middleware at that registration line. The effective generic-resource behavior and intended product-maintenance policy need an endpoint-by-method review. | Default-deny mutable/generated operations. Add explicit server-side role middleware for each privileged method and automated tests that a standard user cannot perform administrative mutations (SR-03; T-03). |
| AZ-03 | Potential weakness requiring validation | `routes/basketItems.ts:65-84` retrieves a basket item only by `req.params.id` before quantity validation. The route uses `appendUserId()` at `server.ts:456`, but the shown middleware does not add an ownership predicate to this lookup. Whether Finale’s later update handler enforces a safe basket relation needs validation; no live request was made. | Ensure every update/delete checks that the basket item belongs to the caller’s current basket before any operation. Add negative tests that change another user’s object identifier (SR-04; T-04/T-05). |
| AZ-04 | Verified security control | Data export is preceded by `appendUserId()` and image-captcha middleware at `server.ts:657-658`; it looks up memories using `req.body.UserId` at `routes/dataExport.ts:18-27`. Because `appendUserId()` writes the field from verified state, the caller does not supply the effective memory owner ID in this path. | Continue to derive identity server-side. Add explicit export re-authentication, response field allowlists, and an audit event because this endpoint aggregates data from multiple stores (SR-09, SR-15). |
| AZ-05 | Potential weakness requiring validation | Angular routes have guards, including administration/accounting guards in `frontend/src/app/app.routing.ts`. Browser guards improve navigation experience but are not a server authorization control. | Treat guards as UI only. Confirm every protected screen’s backing endpoint has independent JWT, role, and ownership enforcement (SR-03). |

## 7. Session management

**Relevant files:** `lib/insecurity.ts`, `routes/login.ts`, `routes/passkey.ts`, `routes/2fa.ts`, `frontend/src/app/login/login.component.ts`, `frontend/src/app/Services/request.interceptor.ts`, `server.ts`.

Session management covers token issuance, storage, transmission, expiry, validation, renewal and invalidation.

| ID | Classification | Implementation, evidence, and why it matters | Recommendation |
|---|---|---|---|
| SM-01 | Verified security control | JWTs are signed with RS256 and an expiry of six hours (`lib/insecurity.ts:54`). `isAuthorized()` uses JWT middleware (`line 52`), and `updateAuthenticatedUsers()` verifies a presented token before placing it in the in-memory map (`lines 186-196`). Login, TOTP and passkey flows all create server-recognized authenticated state (`routes/login.ts:21-26`, `routes/2fa.ts:40-47`, `routes/passkey.ts:61-69`). | Retain signature and expiry verification. Add explicit issuer/audience/algorithm constraints and documented session revocation/rotation behavior (SR-02). |
| SM-02 | Potential weakness requiring validation | The Angular login component writes the token to `localStorage` and creates a cookie with only an expiry option at `frontend/src/app/login/login.component.ts:149-154`. The interceptor sends the local-storage token as a bearer token (`request.interceptor.ts:13-25`). The source call site does not specify `HttpOnly`, `Secure`, or `SameSite`; actual cookie attributes depend on the client library and deployment. | Prefer a session design that minimizes script-readable bearer tokens. If cookies are used, set `Secure`, `HttpOnly`, and an appropriate `SameSite` policy server-side, then implement CSRF defenses for state changes. Apply CSP and XSS prevention as token-theft defenses (SR-02, SR-18). |
| SM-03 | Potential weakness requiring validation | Authenticated user state is held in process memory (`lib/insecurity.ts:31-39`, `186-196`). The reviewed source does not show a persistent revocation list, logout invalidation, or multi-instance session coordination. | Define logout, credential-change and factor-change invalidation. Use a shared/revocable session store or short-lived access tokens with rotation if horizontal scaling is required (SR-02). |
| SM-04 | Potential weakness requiring validation | The JWT lifespan is six hours (`lib/insecurity.ts:54`), whereas the browser-created cookie expiry is eight hours (`login.component.ts:151-153`). This is a consistency issue; runtime behavior was not tested. | Use one centrally defined session policy and align browser storage lifetime, token expiry, renewal and logout semantics. |

## 8. Error handling

**Relevant files:** `server.ts`, `lib/utils.ts`, `routes/verify.ts`, `routes/login.ts`, `routes/fileUpload.ts`, `routes/profileImageUrlUpload.ts`, `routes/dataExport.ts`.

Safe error handling returns useful, non-sensitive client messages while retaining sufficient internal diagnostic evidence.

| ID | Classification | Implementation, evidence, and why it matters | Recommendation |
|---|---|---|---|
| EH-01 | Verified security control | Many async routes are wrapped with `utils.asyncHandler()` during registration, e.g. profile/data export routes in `server.ts:704-705` and `657-658`. The 2FA handler returns a generic 401 on failure (`routes/2fa.ts:48-50`), and profile URL failures log a warning server-side (`routes/profileImageUrlUpload.ts:33-40`). | Use a single production error serializer that maps expected validation/auth failures to safe status/messages and records safe diagnostic context internally. |
| EH-02 | Potential weakness requiring validation | `server.ts:718-720` installs `verify.errorHandlingChallenge()` followed by the `errorhandler` package. No source-visible environment condition limits `errorhandler()` to development. Error content depends on package/runtime behavior, so disclosure was not demonstrated. | Use a production-safe error handler that never returns stack traces, source paths, keys, tokens, database details, or internal hostnames. Enable verbose errors only in local development and test the response policy (SR-18). |
| EH-03 | Potential weakness requiring validation | File upload handlers construct error messages with parser output and original filename, then pass them onward, for example `routes/fileUpload.ts:82-95` and `115-127`. Whether the final client response exposes those details depends on the global error handler. | Log detailed parser errors internally with correlation IDs; return generic client errors. Validate error output for malformed input in an authorized test phase (SR-06, SR-07). |
| EH-04 | Verified security control | Several handlers return explicit failure statuses rather than continuing after missing input: `ensureFileIsPassed()` returns 400 at `routes/fileUpload.ts:19-24`, and profile-image type checks stop on invalid content at `routes/profileImageFileUpload.ts:18-32`. | Continue fail-closed handling. Normalize error response shapes and status codes across APIs to avoid confusing client behavior. |

## 9. Security configuration

**Relevant files:** `server.ts`, `config/default.yml`, `lib/startup/registerWebsocketEvents.ts`, `routes/metrics.ts`, `package.json`.

Security configuration defines the cross-cutting defaults that protect every route: headers, CORS, TLS/origin policy, metrics/log exposure, proxy trust, and external service endpoints.

| ID | Classification | Implementation, evidence, and why it matters | Recommendation |
|---|---|---|---|
| SC-01 | Confirmed issue supported by evidence | `server.ts:183-184` calls `cors()` for `OPTIONS *` and all requests with no restrictive options. The source comment explicitly describes allowing everything. This emits a permissive CORS policy in standard `cors` behavior. Impact still depends on browser credentials and endpoint behavior. | Use an environment-specific allowlist of trusted origins, methods and headers. Do not combine broad origins with credentialed cross-origin use. Add automated configuration tests (SR-18). |
| SC-02 | Verified security control | `server.ts:187-193` applies `helmet.noSniff()`, `helmet.frameguard()`, disables `X-Powered-By`, and sets `Permissions-Policy: payment=(self)`. It also normalizes repeated slashes before later filters at `lines 202-205`. | Build a complete production header policy, including a Content-Security-Policy tailored to the Angular app, HSTS when HTTPS is deployed, Referrer-Policy, and a reviewed Permissions-Policy. |
| SC-03 | Confirmed issue supported by evidence | `/metrics` is registered at `server.ts:714` (and again at `769`) without authentication or network middleware. `routes/metrics.ts` returns the Prometheus registry output. This is a directly observable route configuration. | Bind metrics to a private management network, enforce monitoring authentication/authorization, or protect it at the reverse proxy. Review metric labels for sensitive data (SR-14). |
| SC-04 | Potential weakness requiring validation | The default config’s `server.baseUrl` is HTTP local host and its LLM API URL is also HTTP local host (`config/default.yml:1-23`). This is suitable for local development but does not establish secure production transport. | Require HTTPS externally, use TLS for any remote integration, and keep development/local defaults separate from production configuration (SR-18). |
| SC-05 | Potential weakness requiring validation | Directory/file-serving routes are mounted for `/ftp`, `/encryptionkeys`, `/support/logs`, and `/infrastructure` at `server.ts:270-306`. Individual handlers may apply checks, so exposure of a particular file was not tested. | Disable directory listings and training-only paths outside the lab. Apply default-deny, canonical path checks, least-privilege file permissions, and route-level authorization before serving sensitive operational content (SR-14, SR-16). |
| SC-06 | Verified security control | Socket.IO has an explicit configured CORS origin, `http://localhost:4200`, in `lib/startup/registerWebsocketEvents.ts:17`. | Treat this as a development value. Configure allowed origins per environment; authenticate the handshake and authorize/rate-limit each event (SR-12, SR-18). |

## 10. Sensitive data protection

**Relevant files:** `lib/insecurity.ts`, `models/user.ts`, `models/card.ts`, `routes/payment.ts`, `routes/dataExport.ts`, `routes/order.ts`, `routes/chat.ts`, `config/default.yml`.

Sensitive-data protection controls who can see/use credentials, cryptographic material, personal data, payment data, exports, and externally shared information.

| ID | Classification | Implementation, evidence, and why it matters | Recommendation |
|---|---|---|---|
| SDP-01 | Confirmed issue supported by evidence | A PEM-formatted JWT private key is assigned to `privateKey` in `lib/insecurity.ts:21`, and a fixed HMAC secret is present at `line 42`. These secrets are in application source. Anyone who can read the source gets the signing material used by `authorize()` at `line 54`. | Remove embedded key material. Generate/store secrets in a managed secret service or protected environment configuration; restrict access, rotate keys, add key IDs, and invalidate sessions after rotation (SR-16). |
| SDP-02 | Verified security control | User resource generation excludes `password` and `totpSecret` in `server.ts:517`. Card retrieval uses the authenticated derived `UserId` and returns masked card data rather than the full number in `routes/payment.ts:18-63`. | Keep output field allowlists close to each response contract. Avoid retaining full payment-card data unless a compliant payment architecture requires it; use tokenization/provider vaulting where applicable (SR-09). |
| SDP-03 | Potential weakness requiring validation | The User model stores `totpSecret` as a normal string field (`models/user.ts:109-112`), and setup writes the secret directly to that field (`routes/2fa.ts:123-131`). Application-layer encryption-at-rest or database/disk encryption is not shown in reviewed source. | Encrypt authentication-factor secrets using managed keys, tightly restrict database/file access, and document backup/rotation/recovery controls (SR-10, SR-16). |
| SDP-04 | Potential weakness requiring validation | `routes/dataExport.ts:18-108` aggregates username, email, memories, orders and reviews and returns it as formatted JSON. `appendUserId()` provides a visible ownership control, but no re-authentication, retention limit, download authorization record, or export audit event appears in the reviewed source. | Require recent authentication for exports, minimize returned fields, provide one-time/time-limited delivery, audit the event, and apply clear retention/deletion policy (SR-09, SR-15). |
| SDP-05 | Potential weakness requiring validation | The chat provider is configured with `LLM_API_KEY` and a configurable base URL (`routes/chat.ts:108-113`). Chat messages and tool results travel across an external trust boundary when enabled. The actual provider, TLS, and data-retention terms were not inspected. | Use managed API-key storage, TLS/egress controls, a data classification policy, minimal tool responses, and safe tool-action audit logs. Do not delegate authorization decisions to model instructions (SR-13, SR-16). |
| SDP-06 | Verified security control | Checkout computes order totals from stored product/basket information and creates a PDF server-side (`routes/order.ts:32-107`) rather than accepting a client-provided total. | Add transactions/concurrency controls across stock, wallet, basket clearing and order write operations, and protect generated invoices from unauthorized download (SR-05, SR-09). |

## 11. Security logging and monitoring

**Relevant files:** `server.ts`, `routes/metrics.ts`, `lib/logger.ts`, `routes/order.ts`, `routes/dataExport.ts`, `routes/updateUserProfile.ts`.

Security logging records meaningful security events; monitoring collects and acts on those events. Request logging alone does not necessarily establish an audit trail for sensitive actions.

| ID | Classification | Implementation, evidence, and why it matters | Recommendation |
|---|---|---|---|
| SL-01 | Verified security control | `server.ts:359-368` writes Morgan combined request logs to daily rotated files under `logs/` with a two-day retention setting. The metrics middleware runs for every request at `server.ts:208-209`; `routes/metrics.ts` defines HTTP/file-upload metrics and other gauges. | Retain operational request logs/metrics with access controls and reviewed retention. Alert on authentication abuse, authorization failures, high error rates, upload anomalies, unusual export activity, and external-provider failures (SR-14, SR-15). |
| SL-02 | Potential weakness requiring validation | The reviewed handlers for login, export, payment/address changes, orders and factor changes do not show a common structured audit event containing actor, target, action, outcome and correlation ID. Morgan’s access format is not a substitute for a complete business audit record. | Implement structured audit events for authentication outcomes, role/permission changes, factor enrollment/removal, exports, card/address changes, checkout/wallet actions and administration. Protect audit logs from tampering and define review/retention (SR-15). |
| SL-03 | Potential weakness requiring validation | `/metrics` is publicly registered in source (`server.ts:714`), and `/support/logs` is mounted with directory listing behavior (`lines 303-306`). Network controls were not reviewed. | Restrict metrics/log access to operators, avoid sensitive labels/values, redact secrets/PII, use secure shipping/storage, and monitor access to operational endpoints (SR-14). |
| SL-04 | Unable to determine | The reviewed source does not establish centralized log collection, integrity protection, alert routing, time synchronization, or an incident-response process. | Review deployment and operations configuration in a separately authorized DevSecOps phase. |

## 12. Relevant source files to inspect

| Priority | File | Why inspect it |
|---|---|---|
| 1 | `reference/juice-shop/server.ts` | Central middleware order, route registration, CORS, headers, uploads, logging, metrics, and generated API setup. |
| 1 | `reference/juice-shop/lib/insecurity.ts` | Password hashing, JWT key/signing/verification, authenticated-user map, role and user-ID middleware. |
| 1 | `reference/juice-shop/routes/login.ts` | Login query, session creation and 2FA transition. |
| 1 | `reference/juice-shop/routes/verify.ts` | Challenge/security middleware and error-chain behavior. |
| 1 | `reference/juice-shop/models/user.ts` | Password, role and TOTP-secret persistence. |
| 2 | `reference/juice-shop/routes/basketItems.ts` | Basket item identity and quantity flow. |
| 2 | `reference/juice-shop/routes/order.ts` | Checkout, stock, wallet, order persistence and invoice generation. |
| 2 | `reference/juice-shop/routes/dataExport.ts` | Aggregated personal-data export. |
| 2 | `reference/juice-shop/routes/fileUpload.ts` | ZIP/XML/YAML input parsing and file processing. |
| 2 | `reference/juice-shop/routes/profileImageUrlUpload.ts` | Server-side URL retrieval and file write. |
| 2 | `reference/juice-shop/routes/2fa.ts` and `routes/passkey.ts` | Factor setup/verification and ceremony/session handling. |
| 2 | `reference/juice-shop/routes/chat.ts` | LLM trust boundary, tools, streaming and external API key use. |
| 3 | `reference/juice-shop/frontend/src/app/login/login.component.ts` | Browser token/cookie/session storage behavior. |
| 3 | `reference/juice-shop/frontend/src/app/Services/request.interceptor.ts` | Authentication header propagation. |
| 3 | `reference/juice-shop/config/default.yml` | Development defaults, external endpoints and runtime behavior. |

## 13. Recommendations by priority

### P1

1. Replace MD5 password storage and the concatenated login SQL query (AU-02, IV-01; SR-01, SR-06).
2. Remove source-embedded signing material and adopt managed secrets/key rotation (SDP-01; SR-16).
3. Establish and test a server-side authorization matrix for generated and custom APIs, including object ownership (AZ-02/AZ-03; SR-03, SR-04).
4. Harden session storage/lifecycle and authentication abuse defenses (SM-02/SM-03, AU-03; SR-01, SR-02).
5. Restrict server-side URL retrieval with a robust outbound policy (IV-04; SR-08).

### P2

1. Enforce upload allowlists, parser/archive limits, safe storage and access-controlled download behavior (IV-02, EH-03; SR-07).
2. Restrict `/metrics`, logs, directories and API documentation to appropriate operator networks/identities (SC-03/SC-05, SL-03; SR-14).
3. Improve sensitive data protection for TOTP data, exports, checkout integrity and LLM tool/data boundaries (SDP-03 through SDP-06; SR-05, SR-09, SR-13).
4. Define resource budgets and monitoring for uploads, parsers, chat streams and public account endpoints (AU-03; SR-11).

### P3

1. Implement structured, protected audit logging for sensitive business/security actions (SL-02; SR-15).
2. Authenticate and authorize Socket.IO connections/events and add event-specific limits (SC-06; SR-12).
3. Complete a deployment review for TLS, proxy trust, logging pipeline, host controls and production CORS/origin policy (SC-04, SL-04; SR-18).

## 14. Limitations and uncertainties

- This is a manual source-code review only. No routes were invoked and no impact was demonstrated.
- Juice Shop intentionally contains insecure training challenges. A confirmed source-code issue identifies the implementation, not a production deployment conclusion.
- Cookie library defaults, reverse proxy behavior, TLS, CORS deployment policy, database/disk encryption, firewall/egress controls, key permissions, log access, CI/CD safeguards, and external-provider configuration were not verified.
- The generated Finale REST layer needs method-by-method runtime/automated authorization validation; reviewing registration code alone cannot prove all effective policies.
- No automated scanning or dependency-vulnerability matching was performed, as required by scope.

## 15. Learning questions

1. What is the difference between validating input and parameterizing a database query?
2. Why is MD5 unsuitable for storing passwords even if the database is private?
3. How do authentication, role-based authorization, and object-level authorization solve different problems?
4. Why are Angular route guards insufficient protection for a sensitive backend API?
5. What are the trade-offs between a bearer token in local storage and a secure HttpOnly cookie?
6. Why should a server validate the destination of a user-supplied URL before calling `fetch()`?
7. Why does an upload allowlist need to validate content as well as its filename extension?
8. What makes a business audit event different from a normal HTTP access-log entry?
9. Why should metrics and API documentation often be treated as management interfaces?
10. Why does a source-code observation still need deployment and runtime validation before it becomes a confirmed production security finding?
