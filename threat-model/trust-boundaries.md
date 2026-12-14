# Phase 2 Trust Boundaries

## What a trust boundary means

A **trust boundary** is crossed when data moves between actors or components with different levels of trust. Data crossing a boundary must be treated as untrusted until it is authenticated, authorized, validated, and safely processed. This document describes expected controls; it does not assert that all controls are currently sufficient.

Unless a path begins with `reference/juice-shop/`, source paths are relative to `reference/juice-shop/`.

| Boundary ID | Boundary | What crosses it | Trust level | Controls that should exist | Why it matters | Evidence |
|---|---|---|---|---|---|---|
| TB-01 | User/browser → Angular SPA | Navigation, form data, uploaded files, browser-stored values | Untrusted | Client validation for usability; output encoding; no reliance on client guards for authorization | A user controls the browser and can alter client-side state or requests. | `frontend/src/app/app.routing.ts`; `frontend/src/app/Services/*.service.ts` |
| TB-02 | Browser/Angular → Express | HTTP method/path/header/query/body, bearer token, cookies, multipart uploads | Untrusted except for server-verified credentials | HTTPS in deployment, request-size/type limits, schema validation, JWT verification, CSRF strategy where cookie auth is used, server-side authorization and error handling | This is the main application entry boundary. | `server.ts`; `request.interceptor.ts`; `lib/insecurity.ts` |
| TB-03 | Browser storage → request interceptor | `token` and `email` copied from local storage into headers; login also sets a token cookie | Client-controlled until verified | Minimize token exposure, secure storage strategy, strict CSP/XSS prevention, server-side token verification and expiry/revocation | A script running in the browser can influence this data; tokens represent identity. | `login.component.ts`; `request.interceptor.ts`; `lib/insecurity.ts` |
| TB-04 | Express handlers → SQLite/Sequelize | Validated business parameters and model operations for users, cards, baskets, wallet, etc. | Application-trusted only after validation/authorization | Parameterized queries/ORM safe use, object ownership checks, transactions for multi-step changes, least-privilege filesystem/database access | This boundary protects durable account and commerce records. | `models/index.ts`; `models/relations.ts`; `server.ts`; route handlers |
| TB-05 | Express handlers → MarsDB collections | Order and review reads/writes | Application-trusted only after validation/authorization | Query construction discipline, record ownership checks, data validation, backup/retention policy | Orders and reviews are held outside the primary SQLite model store. | `data/mongodb.ts`; `routes/order.ts`; `routes/dataExport.ts`; review routes |
| TB-06 | Express → filesystem | Uploaded bytes, generated PDFs, file lookup names, static file responses | Untrusted input can reach the boundary | Store uploads outside public content where possible, canonical paths, allowlisted types, malware/content review as appropriate, size/quota controls, access checks | Disk writes and later file serving join untrusted content to a server resource. | `server.ts`; `routes/fileUpload.ts`; `routes/profileImageFileUpload.ts`; `routes/order.ts`; `routes/fileServer.ts` |
| TB-07 | Express ↔ Socket.IO client | Connection handshake and application event payloads | Client-originated events are untrusted | Origin policy, authentication during handshake, authorization per event, payload schemas and rate limits | A persistent channel can bypass assumptions made for ordinary request/response traffic. | `lib/startup/registerWebsocketEvents.ts`; `Services/socket-io.service.ts` |
| TB-08 | Express → LLM provider | Chat messages, system instructions, tool outputs, API key and streamed reply | External service is separately trusted/configured; response is untrusted content | Secret management, egress allowlist/TLS, data minimization, output handling, tool authorization, timeouts/rate limits, audit logging | External processing can affect confidentiality, availability and business decisions. | `routes/chat.ts`; `config/default.yml` |
| TB-09 | Browser → Google user-info service | OAuth access token and user-info request | External service; browser token is sensitive | OAuth best practices, redirect/issuer validation, minimal scopes, token handling and error controls | A third party receives a token directly from the browser. | `frontend/src/app/Services/user.service.ts`; `config/default.yml` |
| TB-10 | App/browser ↔ Web3 ecosystem | Wallet/NFT-related requests and responses | External provider/wallet behavior is not established | User confirmation, provider/chain validation, transaction signing boundaries, input and response validation | Financial-like or identity-linked Web3 actions can have irreversible effects. | `/rest/web3/*` registrations in `server.ts`; `frontend/src/app/wallet-web3/`; `routes/web3Wallet.ts` |
| TB-11 | Application → operators/monitoring | Logs, metrics and diagnostics | Operational consumers are separate trust principals | Authenticated/network-restricted monitoring, log redaction, integrity/retention controls, alerting | Operational data can aid incident response or reveal sensitive technical information. | `server.ts`; `routes/metrics.ts`; `logs/` |

## Trust-boundary diagram

```mermaid
flowchart LR
  User["External user / browser"]
  Storage["Browser local/session storage and cookie"]
  SPA["Angular SPA"]

  subgraph App["OWASP Juice Shop process"]
    Express["Express middleware and routes"]
    Auth["JWT, identity and role helpers"]
    Business["Business handlers\norders, profiles, exports, uploads"]
    Socket["Socket.IO server"]
  end

  SQLite[("SQLite / Sequelize")]
  Mars[("MarsDB orders and reviews")]
  FS[("Filesystem\nFTP, uploads, logs, keys")]
  LLM["OpenAI-compatible LLM"]
  Google["Google user-info"]
  Web3["Web3 provider/wallet ecosystem"]
  Ops["Monitoring / operators"]

  User -->|"TB-01: input/navigation"| SPA
  Storage -->|"TB-03: token/email/cookie"| SPA
  SPA -->|"TB-02: HTTP, bearer token, files"| Express
  SPA <-->|"TB-07: socket events"| Socket
  Express --> Auth
  Auth --> Business
  Business -->|"TB-04"| SQLite
  Business -->|"TB-05"| Mars
  Business -->|"TB-06"| FS
  Business -.->|"TB-08: chat data/tool results"| LLM
  SPA -.->|"TB-09: OAuth user info"| Google
  Business -.->|"TB-10"| Web3
  SPA -.->|"TB-10"| Web3
  Express -->|"TB-11: logs/metrics"| Ops
```

Dashed external flows are present in source/configuration but may be disabled or unavailable in a particular lab runtime.
