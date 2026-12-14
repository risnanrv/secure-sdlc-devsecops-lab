# Component Inventory

This inventory groups implementation files into architectural components. “Input” and “output” mean the main data entering or leaving the component, not every individual field.

Unless a path begins with `reference/juice-shop/`, source paths in this document are relative to `reference/juice-shop/`.

| Component | Responsibility | Important source paths | Input → output | Communicates with |
|---|---|---|---|---|
| Angular application shell and routes | Boots the SPA and maps `/#/...` browser paths to screens; guards selected routes | `reference/juice-shop/frontend/src/main.ts`; `frontend/src/app/app.routing.ts`; `frontend/src/app/app.component.ts` | Browser navigation and UI events → rendered components | Angular services, router guards, HTTP client |
| Angular feature UI | Product search, basket, account, checkout, admin, privacy, chat, 2FA/passkey and training screens | `reference/juice-shop/frontend/src/app/` feature folders | User input → service calls and UI state | Angular services, browser storage, Socket.IO |
| Angular API service layer | Wraps endpoint calls in typed/observable client methods | `frontend/src/app/Services/*.service.ts`; examples: `user.service.ts`, `product.service.ts`, `basket.service.ts` | UI parameters → HTTP requests/responses | Express `/api`, `/rest`, and special endpoints |
| Browser authentication state | Attaches bearer token/email to requests; stores login result and basket identifier | `frontend/src/app/Services/request.interceptor.ts`; `frontend/src/app/login/login.component.ts` | Stored token/email → request headers; login response → local/session storage and cookie | Angular HTTP client, login endpoint, route guards |
| Node application bootstrap | Validates basic dependencies then starts the backend | `reference/juice-shop/app.ts` | Process startup → `server.start()` | Server module |
| Express server and middleware pipeline | Creates HTTP server, serves static content, parses requests, logs, measures, applies guards, registers all routes | `reference/juice-shop/server.ts` | HTTP request → middleware/handler response | Route handlers, models, static files, Socket.IO |
| Generated REST API | Generates resource endpoints for selected Sequelize models, e.g. Users, Products, Cards, Addresses, Challenges | `reference/juice-shop/server.ts` (the `finale.resource` loop) | `/api/<Model>s` request → JSON resource response | Sequelize models, authorization middleware |
| Custom REST and special endpoints | Implements use cases not represented by generic model CRUD: login, search, basket, checkout, profile, upload, 2FA, passkeys, export, chat, Web3, B2B | `reference/juice-shop/routes/`; route registration in `server.ts` | HTTP request → JSON, redirect, streamed response, file, or error | Security helpers, models, MarsDB, filesystem, external services |
| Authentication and authorization helpers | Creates and verifies JWTs, tracks authenticated users, appends user ID, checks selected roles | `reference/juice-shop/lib/insecurity.ts`; `routes/login.ts`; `routes/verify.ts` | Credentials/JWT/cookies/headers → authenticated identity or authorization decision | Express middleware, User/Basket models, frontend interceptor |
| 2FA and passkeys | Supports second factor and WebAuthn credential lifecycle | `reference/juice-shop/routes/2fa.ts`; `routes/passkey.ts`; `models/passkey.ts` | TOTP/WebAuthn ceremony data → status, credential records, login result | Security helpers, User/Passkey models, browser WebAuthn API |
| Relational persistence | Defines SQLite models and table relationships for users, cards, addresses, baskets, products, etc. | `reference/juice-shop/models/index.ts`; `models/relations.ts`; `models/*.ts` | Model operations → SQLite reads/writes | Route handlers, startup data creator |
| Orders and reviews store | Maintains MarsDB collections for order history and product reviews | `reference/juice-shop/data/mongodb.ts`; `routes/order.ts`; `routes/showProductReviews.ts` | Order/review data → collection documents/query results | Order, review, export, chat handlers |
| Startup data and configuration | Loads YAML/config/static data and seeds data after schema sync | `reference/juice-shop/config/default.yml`; `data/datacreator.ts`; `data/static/` | Config/static records → initialized app state | Sequelize, MarsDB, application server |
| File and static-content handling | Serves SPA/public files and handles complaint/profile/memory uploads; generates order PDFs | `server.ts`; `routes/fileServer.ts`; `routes/fileUpload.ts`; `routes/profileImageFileUpload.ts`; `routes/order.ts` | File upload/static request → disk write, file download, or response | Filesystem paths, user/order/memory models |
| Real-time notification channel | Opens Socket.IO on the HTTP server and emits application/challenge notifications | `reference/juice-shop/lib/startup/registerWebsocketEvents.ts`; `frontend/src/app/Services/socket-io.service.ts` | Socket events → browser notifications/events | Node HTTP server, browser Socket.IO client |
| Chat/LLM adapter | Streams chat output and offers server-side product/review/order/coupon tools | `reference/juice-shop/routes/chat.ts`; `config/default.yml` | Chat messages → server-sent event stream | OpenAI-compatible LLM endpoint, SQLite, MarsDB, metrics |

## Database model groups

**Verified relational model files:** Address, Basket, BasketItem, Captcha, Card, Challenge, ChallengeDependency, Complaint, Delivery, Feedback, Hint, ImageCaptcha, Memory, Passkey, PrivacyRequest, Product, Quantity, Recycle, SecurityAnswer, SecurityQuestion, User, and Wallet (`reference/juice-shop/models/`).

**Verified relationship examples:** a User owns Addresses, Baskets, Cards, Memories, PrivacyRequests, Recycles, SecurityAnswers, Wallets, and Passkeys; Baskets and Products have a many-to-many relationship through BasketItem. See `reference/juice-shop/models/relations.ts`.
