# Phase 2 STRIDE Threat Model

## How to read this model

STRIDE is a structured way to ask six questions: can someone impersonate (**Spoofing**), change data (**Tampering**), deny an action (**Repudiation**), see data (**Information Disclosure**), make the service unavailable (**Denial of Service**), or gain permissions (**Elevation of Privilege**)?

Each entry is a **potential threat**, based on source-level architecture and code paths. It is not a confirmed vulnerability and was not tested. “Existing controls” lists only controls observed in source; an observed control is not a claim that it is sufficient.

Unless a path begins with `reference/juice-shop/`, source paths are relative to `reference/juice-shop/`.

## T-01 — Session or identity spoofing

| Field | Assessment |
|---|---|
| Threat ID | T-01 |
| Component | Login, JWT issuance, browser token propagation, protected routes |
| STRIDE Category | Spoofing |
| Threat Description | A party could attempt to act as another user by replaying, stealing, altering, or otherwise obtaining a session token. |
| Attack Scenario | At a conceptual level, a token exposed in a browser context or reused beyond its intended lifecycle could be presented to protected routes. |
| Affected Assets | A-01, A-02, A-04 through A-12 |
| Potential Impact | Account takeover; unauthorized actions and access in the user’s security context. |
| Existing Controls | JWTs are signed with RS256 and have a six-hour expiry; `isAuthorized()` is mounted on selected routes; tokens are verified and reloaded into the authenticated-user map. |
| Recommended Mitigation | Keep bearer tokens out of script-readable storage where feasible; use secure, HttpOnly, SameSite cookies or another carefully designed session strategy; add revocation/rotation and server-side session invalidation; consistently validate token issuer, audience, expiry and required claims; protect against XSS. |
| Evidence/Source Files | `lib/insecurity.ts`; `routes/login.ts`; `server.ts`; `frontend/src/app/login/login.component.ts`; `frontend/src/app/Services/request.interceptor.ts` |

## T-02 — Credential abuse against public authentication interfaces

| Field | Assessment |
|---|---|
| Threat ID | T-02 |
| Component | Login, registration, reset-password and 2FA verification |
| STRIDE Category | Spoofing |
| Threat Description | Attackers could attempt credential guessing, credential stuffing, registration abuse, or recovery-flow abuse. |
| Attack Scenario | An automated client repeatedly sends credentials or recovery/2FA values to public account endpoints in an effort to obtain a valid session or disrupt accounts. |
| Affected Assets | A-01, A-02, A-04, A-05 |
| Potential Impact | Account compromise, account lockout/support burden, or authentication-service degradation. |
| Existing Controls | Password reset and 2FA endpoints have visible Express rate-limit middleware; 2FA verifies a signed temporary token and TOTP value. |
| Recommended Mitigation | Apply consistent per-account and per-source abuse controls to login, registration, reset and factor-verification endpoints; use monitoring and safe throttling; enforce modern password hashing and password policy; use generic responses; require re-authentication for sensitive recovery changes. |
| Evidence/Source Files | `server.ts`; `routes/login.ts`; `routes/resetPassword.ts`; `routes/2fa.ts`; `models/user.ts` |

## T-03 — Privilege escalation through incomplete server-side authorization

| Field | Assessment |
|---|---|
| Threat ID | T-03 |
| Component | Generated `/api/*` resources and administrative/accounting actions |
| STRIDE Category | Elevation of Privilege |
| Threat Description | A route that verifies only that a caller is signed in, or relies on a UI guard, might not enforce the role and action required by the business function. |
| Attack Scenario | An authenticated low-privilege user sends a request directly to an API method intended for a higher-privilege workflow, bypassing the normal UI. |
| Affected Assets | A-01, A-02, A-07, A-09, A-10, A-14 |
| Potential Impact | Unauthorized management of records, business data changes, or access to administrative functions. |
| Existing Controls | Server routes visibly use `isAuthorized()`, `isAccounting()`, `denyAll()`, and an IP filter on selected paths; Angular has role guards. |
| Recommended Mitigation | Establish an endpoint-by-method authorization matrix; enforce least privilege server-side for every generated and custom action; default-deny privileged mutations; test role/tenant/object authorization independently of the UI. |
| Evidence/Source Files | `server.ts`; `lib/insecurity.ts`; `frontend/src/app/app.guard.ts`; `frontend/src/app/app.routing.ts` |

## T-04 — Cross-user object access or modification

| Field | Assessment |
|---|---|
| Threat ID | T-04 |
| Component | Baskets, basket items, addresses, cards, orders and exports |
| STRIDE Category | Tampering; Information Disclosure |
| Threat Description | Object identifiers in paths or bodies could be changed to target another user’s records if every read/write path does not bind the object to the authenticated user. |
| Attack Scenario | A signed-in user changes a numeric record or basket identifier in a request and the handler processes it without validating ownership. |
| Affected Assets | A-04, A-06 through A-12 |
| Potential Impact | Disclosure, alteration, deletion, or business misuse of another user’s data. |
| Existing Controls | Address/card handlers query with `UserId` derived by `appendUserId()`; basket handler checks user/basket state in selected flows. |
| Recommended Mitigation | Use a common authorization policy that scopes every database operation by authenticated owner/role; never accept ownership fields from the client; add automated negative tests for each object-level endpoint. |
| Evidence/Source Files | `server.ts`; `lib/insecurity.ts`; `routes/address.ts`; `routes/payment.ts`; `routes/basket.ts`; `routes/basketItems.ts`; `routes/dataExport.ts` |

## T-05 — Commerce and wallet data tampering

| Field | Assessment |
|---|---|
| Threat ID | T-05 |
| Component | Basket, coupon, checkout, stock, wallet and order history |
| STRIDE Category | Tampering |
| Threat Description | Client-influenced identifiers, quantities, coupon inputs, payment selections or concurrent requests could undermine intended transaction integrity if not recomputed and authorized on the server. |
| Attack Scenario | A client submits modified basket/order data or performs overlapping checkout-related requests to seek an unintended price, balance, quantity, or delivery outcome. |
| Affected Assets | A-07, A-08, A-09, A-10 |
| Potential Impact | Incorrect orders, inventory inconsistency, wallet loss, or inaccurate accounting records. |
| Existing Controls | Checkout calculates order totals server-side from basket/product data; selected basket-item checks enforce stock/limit logic; order operations use Sequelize models and MarsDB insertion. |
| Recommended Mitigation | Recalculate all security-relevant values server-side; bind basket/order to identity; use database transactions and concurrency controls for stock/wallet updates; validate state transitions; create integrity-focused tests. |
| Evidence/Source Files | `routes/order.ts`; `routes/basket.ts`; `routes/basketItems.ts`; `routes/coupon.ts`; `routes/wallet.ts`; `models/relations.ts` |

## T-06 — Excessive disclosure through account, export, order, or card data

| Field | Assessment |
|---|---|
| Threat ID | T-06 |
| Component | User, card, address, order-history and data-export interfaces |
| STRIDE Category | Information Disclosure |
| Threat Description | Sensitive values could be returned to an unauthorized caller or more broadly than a use case needs. |
| Attack Scenario | A caller reaches a data endpoint with a valid but insufficiently scoped session, or an export combines records without strict requester-to-record binding. |
| Affected Assets | A-04, A-06, A-08, A-09, A-12 |
| Potential Impact | Personal-data disclosure, payment-data exposure, privacy harm, and compliance impact. |
| Existing Controls | The generated User resource excludes `password` and `totpSecret`; card retrieval filters by derived `UserId`; export checks for a logged-in user and builds its response from multiple stores. |
| Recommended Mitigation | Apply data minimization and field allowlists; centralize object-level authorization; use export-specific authorization, re-authentication and audit events; mask/redact sensitive values; test unauthorized and cross-user access cases. |
| Evidence/Source Files | `server.ts`; `routes/payment.ts`; `routes/address.ts`; `routes/dataExport.ts`; `models/card.ts`; `models/user.ts` |

## T-07 — Unsafe file-content processing or file exposure

| Field | Assessment |
|---|---|
| Threat ID | T-07 |
| Component | Upload endpoints, profile images, ZIP/XML/YAML handlers, FTP/static file serving |
| STRIDE Category | Tampering; Information Disclosure; Denial of Service |
| Threat Description | Untrusted files or filenames can create risks when parsed, stored, or later served to a browser. |
| Attack Scenario | A user supplies a crafted upload or requests a server-stored file; unsafe interpretation, path handling, resource use, or public delivery could affect data or availability. |
| Affected Assets | A-04, A-08, A-10, A-11, A-13 |
| Potential Impact | Data exposure/modification, unsafe content delivery, or service degradation. |
| Existing Controls | Memory upload has a 200,000-byte limit; profile images are inspected with `file-type`; profile paths are based on authenticated user ID; special upload handlers have some checks and timeouts. |
| Recommended Mitigation | Store untrusted uploads outside web-served paths; use strict allowlists and safe parsers; enforce archive extraction limits and canonical paths; perform authorization on downloads; set safe response headers; quarantine/scan where appropriate. |
| Evidence/Source Files | `server.ts`; `routes/fileUpload.ts`; `routes/profileImageFileUpload.ts`; `routes/profileImageUrlUpload.ts`; `routes/fileServer.ts` |

## T-08 — Server-side request abuse through remote profile-image retrieval

| Field | Assessment |
|---|---|
| Threat ID | T-08 |
| Component | Profile-image-by-URL feature |
| STRIDE Category | Information Disclosure; Tampering; Denial of Service |
| Threat Description | A user-supplied URL is fetched by the application server, potentially crossing into network locations a browser could not reach. |
| Attack Scenario | An authenticated user supplies a URL that causes the server to request an unexpected destination, consume resources, or persist an unexpected response. |
| Affected Assets | A-04, A-10, A-11, A-14 |
| Potential Impact | Internal service/data exposure, unwanted outbound requests, disk consumption, or availability impact. |
| Existing Controls | The handler requires a user in the authenticated-user map and handles failed retrieval; it limits the filename extension used for the output path. |
| Recommended Mitigation | Allowlist outbound scheme/host/port; resolve and block private, loopback and link-local addresses after DNS resolution; limit redirects, response size and time; isolate egress; validate downloaded image content before persistence. |
| Evidence/Source Files | `server.ts`; `routes/profileImageUrlUpload.ts` |

## T-09 — Injection through dynamically handled input

| Field | Assessment |
|---|---|
| Threat ID | T-09 |
| Component | Login query, document queries, parser/evaluator-adjacent routes and text inputs |
| STRIDE Category | Tampering; Information Disclosure; Elevation of Privilege |
| Threat Description | Input that reaches a query, interpreter, template, parser, or database operation without the intended separation can change the operation performed. |
| Attack Scenario | A client submits specially structured text into an interface whose backend builds a command/query/expression or delegates parsing, altering the intended meaning. |
| Affected Assets | A-01 through A-12, A-14 |
| Potential Impact | Unauthorized access, data disclosure/modification, or server instability depending on the sink. |
| Existing Controls | Some handlers use Sequelize models/ORM; B2B evaluation has a time limit; upload types have route-level checks. These do not replace a sink-by-sink assessment. |
| Recommended Mitigation | Use parameterized APIs and structured query builders; remove unnecessary dynamic evaluation; apply strict schema validation; isolate parsers; encode output by context; add regression tests for hostile input classes. |
| Evidence/Source Files | `routes/login.ts`; `routes/b2bOrder.ts`; `routes/fileUpload.ts`; `data/mongodb.ts`; `routes/chat.ts` |

## T-10 — Resource exhaustion or service degradation

| Field | Assessment |
|---|---|
| Threat ID | T-10 |
| Component | Login/registration, uploads/parsers, B2B processing, data export, chat streaming and database work |
| STRIDE Category | Denial of Service |
| Threat Description | Repeated or expensive requests can consume CPU, memory, disk, connections, external-provider capacity, or database capacity. |
| Attack Scenario | A client sends high-rate requests, many streams, large/malformed content within limits, or inputs that trigger expensive processing. |
| Affected Assets | A-10, A-11, A-13, A-15 and availability of all user-facing functions |
| Potential Impact | Slowdown, failed requests, increased cost, or loss of observability. |
| Existing Controls | File memory upload limit; timeouts in B2B evaluation; rate limiting for password reset and 2FA; chat limits LLM steps/retries. |
| Recommended Mitigation | Apply endpoint-specific rate/concurrency/size/time budgets; stream rather than buffer where safe; queue costly work; add connection and egress limits; establish capacity monitoring and alert thresholds. |
| Evidence/Source Files | `server.ts`; `routes/fileUpload.ts`; `routes/b2bOrder.ts`; `routes/dataExport.ts`; `routes/chat.ts`; `routes/metrics.ts` |

## T-11 — External LLM/tool boundary misuse or disclosure

| Field | Assessment |
|---|---|
| Threat ID | T-11 |
| Component | Chat endpoint, LLM provider and server-side tools |
| STRIDE Category | Information Disclosure; Tampering; Elevation of Privilege |
| Threat Description | Untrusted chat input or model output could influence tool use, disclose more data than intended, or make the application depend on an external service’s behavior. |
| Attack Scenario | A user crafts conversation content intended to cause an unexpected tool invocation, or sensitive tool output is sent to/from the configured provider. |
| Affected Assets | A-04, A-07, A-08, A-15 |
| Potential Impact | Unintended business actions, order/review data disclosure, policy bypass, or external-service cost/availability issues. |
| Existing Controls | Chat tools are defined server-side; the order tool checks user identity and ownership; the stream has a maximum step count and configured retry count. |
| Recommended Mitigation | Enforce authorization and business rules independently of model instructions; minimize tool scopes and returned fields; require deterministic server-side policy checks for state changes; protect API keys; log tool actions safely; isolate outbound data. |
| Evidence/Source Files | `routes/chat.ts`; `config/default.yml`; `data/mongodb.ts`; `models/user.ts` |

## T-12 — Socket event spoofing or notification abuse

| Field | Assessment |
|---|---|
| Threat ID | T-12 |
| Component | Socket.IO server and Angular Socket.IO client |
| STRIDE Category | Spoofing; Tampering; Denial of Service |
| Threat Description | Socket events could be emitted or consumed without the identity, origin, schema, or rate controls appropriate to the event. |
| Attack Scenario | A browser connection sends unexpected event payloads or opens many connections to influence notifications or consume server capacity. |
| Affected Assets | A-02, A-07, A-13 and availability of the application |
| Potential Impact | Misleading UI state, challenge/training state manipulation, or resource consumption. |
| Existing Controls | Socket.IO is configured with an explicit `http://localhost:4200` CORS origin; events are handled in a single registration module. |
| Recommended Mitigation | Authenticate the handshake, authorize each event, validate payload schemas, apply per-event rate limits, bind notifications to user/session, and restrict origins per deployment. |
| Evidence/Source Files | `lib/startup/registerWebsocketEvents.ts`; `frontend/src/app/Services/socket-io.service.ts` |

## T-13 — Operational data disclosure

| Field | Assessment |
|---|---|
| Threat ID | T-13 |
| Component | Metrics, logs, directory/file-serving paths and API documentation |
| STRIDE Category | Information Disclosure |
| Threat Description | Operational endpoints, logs, metrics, directory indexes or documentation can reveal information that supports further unauthorized activity. |
| Attack Scenario | An unauthenticated or insufficiently authorized party requests an operational route and obtains service, route, usage, diagnostic, or file metadata. |
| Affected Assets | A-03, A-08, A-10, A-13, A-14 |
| Potential Impact | Exposure of operational intelligence, customer activity indicators, source/configuration clues, or keys/files depending on access policy. |
| Existing Controls | File-serving paths include route-specific logic; metrics use Prometheus content type; access logs rotate. No deployment access policy was verified. |
| Recommended Mitigation | Require authentication or network isolation for metrics/admin/docs; disable directory listing outside training needs; redact secrets/PII in logs; enforce least-privilege file access; define retention and integrity protections. |
| Evidence/Source Files | `server.ts`; `routes/metrics.ts`; `routes/fileServer.ts`; `swagger.yml` |

## T-14 — Insufficient accountability for sensitive actions

| Field | Assessment |
|---|---|
| Threat ID | T-14 |
| Component | Authentication, profile, payment, order, admin, privacy and external-tool actions |
| STRIDE Category | Repudiation |
| Threat Description | A party may be able to dispute a security-sensitive action if logs do not capture a reliable, protected audit record with identity and outcome. |
| Attack Scenario | After an order, payment method change, profile change, role-relevant action, export or integration call, the system cannot reconstruct who performed what and when. |
| Affected Assets | A-06, A-08, A-09, A-12, A-13 |
| Potential Impact | Difficult incident response, dispute resolution, compliance evidence gaps, and undetected abuse. |
| Existing Controls | Morgan combined request logging is configured with daily file rotation; Prometheus captures aggregate metrics. |
| Recommended Mitigation | Define audit events for sensitive actions; capture authenticated subject, target, outcome, correlation ID and safe context; protect logs against alteration; use synchronized time, retention, review and alerting. |
| Evidence/Source Files | `server.ts`; `routes/metrics.ts`; `routes/order.ts`; `routes/dataExport.ts`; `routes/updateUserProfile.ts` |

## T-15 — Key, configuration or dependency compromise

| Field | Assessment |
|---|---|
| Threat ID | T-15 |
| Component | Key material, configuration, package manifests, build and runtime environment |
| STRIDE Category | Tampering; Information Disclosure; Elevation of Privilege |
| Threat Description | Modification or disclosure of signing material, configuration, environment variables, or dependencies can change trust decisions or expose secrets. |
| Attack Scenario | An attacker with repository, build, host, or configuration access alters an integration endpoint/dependency or reads key material/API credentials. |
| Affected Assets | A-02, A-03, A-10, A-14, A-15 |
| Potential Impact | Session forgery, data exposure, supply-chain compromise, or broad application compromise. |
| Existing Controls | npm lockfiles and package manifests exist; the LLM key is read from an environment variable; JWT public key is read from a file. Runtime secret-management controls were not verified. |
| Recommended Mitigation | Use managed secrets rather than source-controlled keys; rotate and restrict access; protect CI/CD and dependency lockfiles; generate SBOMs; verify dependency provenance; review configuration changes; separate lab-only insecure material from production assets. |
| Evidence/Source Files | `lib/insecurity.ts`; `routes/chat.ts`; `config/default.yml`; `package.json`; `frontend/package.json`; `encryptionkeys/` |
