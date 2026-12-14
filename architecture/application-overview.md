# OWASP Juice Shop: Application Overview

## Scope and evidence

This Phase 1 review is an architecture reading exercise only. It is based on the source at `reference/juice-shop/`; no application code was changed, no application was started, and no security testing or scanning was performed.

Statements labelled **Verified** come directly from the inspected source. **Assumption / follow-up** marks an item that cannot be established by source inspection alone.

## Executive summary

**Verified:** OWASP Juice Shop is a browser-based single-page application (SPA) backed by one Node.js process. The same Express application serves the compiled Angular frontend, exposes HTTP endpoints, initializes the application data, and attaches a Socket.IO server. The default configuration listens on port 3000.

The frontend is an Angular application that runs in the browser. It has screens for shopping, accounts, basket and orders, administration, privacy, 2FA/passkeys, a chatbot, and training/challenge features. It uses Angular services to make HTTP requests to the backend.

The backend is an Express application. Its `server.ts` file builds the middleware pipeline, applies route-specific authentication or authorization middleware, registers generated REST endpoints for Sequelize models, registers custom endpoints, serves files, and finally falls back to the Angular `index.html` for browser routes.

Persisted application data is split between a SQLite database accessed through Sequelize models and two MarsDB collections used for orders and reviews. At startup, the application synchronizes the SQLite schema and loads seed data.

## Architecture at a glance

| Layer | Verified role | Main evidence |
|---|---|---|
| Browser client | Angular SPA, views, guards, services, HTTP interceptor | `reference/juice-shop/frontend/src/main.ts`, `frontend/src/app/app.routing.ts` |
| Web/API server | Express middleware, static serving, REST/custom endpoints | `reference/juice-shop/server.ts` |
| Business handlers | Feature-specific request handling such as login, basket, order, upload | `reference/juice-shop/routes/` |
| Authentication/authorization | JWT creation/verification, authenticated-user tracking, role helpers | `reference/juice-shop/lib/insecurity.ts`, `routes/login.ts` |
| Relational persistence | Sequelize models over SQLite file `data/juiceshop.sqlite` | `reference/juice-shop/models/index.ts`, `models/relations.ts` |
| Document-style persistence | MarsDB in-process collections for orders and reviews | `reference/juice-shop/data/mongodb.ts` |
| Real-time events | Socket.IO notifications and challenge-related events | `reference/juice-shop/lib/startup/registerWebsocketEvents.ts` |
| Optional integrations | Google user-info request from browser; configurable OpenAI-compatible LLM endpoint; Web3 support | `frontend/src/app/Services/user.service.ts`, `routes/chat.ts`, `config/default.yml` |

## Important lifecycle

**Verified startup path:** `app.ts` validates basic dependencies, imports `server.ts`, and calls `start()`. `start()` synchronizes SQLite with `force: true`, waits for preconditions, runs the data creator, listens on the configured port, and registers Socket.IO events. See `reference/juice-shop/app.ts` and `reference/juice-shop/server.ts`.

**Verified request path:** Express applies cross-cutting middleware (compression, CORS, selected Helmet headers, parsers, logging, metrics, and route-specific guards), dispatches a matching route, and sends a response. Unknown non-API/non-REST browser routes are sent to Angular's `index.html` by `routes/angular.ts`.

## Boundaries of this review

This is not a deployment review. TLS termination, reverse proxies, firewall rules, secrets injection, real database deployment, and actual enabled integrations depend on the runtime environment and were not verified. The source intentionally contains security training material; this document therefore identifies review priorities without classifying any finding as a confirmed vulnerability.
