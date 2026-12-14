# Application Architecture and Data Flow

Unless a path begins with `reference/juice-shop/`, source paths in this document are relative to `reference/juice-shop/`.

## Server entry points and routing

### Entry points

- **Process entry point:** `reference/juice-shop/app.ts` calls `server.start()` after a basic dependency check.
- **Backend composition root:** `reference/juice-shop/server.ts` creates `express()` and `new http.Server(app)`.
- **Browser entry point:** `reference/juice-shop/frontend/src/main.ts` bootstraps Angular `AppComponent`.
- **Client routing:** `frontend/src/app/app.routing.ts` uses hash routing (`/#/path`).
- **SPA fallback:** `routes/angular.ts` sends `frontend/dist/frontend/index.html` when the path does not start with `/api` or `/rest`.

### API structure

**Verified:** routes are centrally registered in `server.ts`, rather than in separate Express router modules.

| Namespace | Purpose | Examples / evidence |
|---|---|---|
| `/api/*` | Generated CRUD-style REST resources for Sequelize models | `/api/Users`, `/api/Products`, `/api/BasketItems`, `/api/Cards`; generated with `finale-rest` in `server.ts` |
| `/rest/*` | Custom business endpoints | `/rest/user/login`, `/rest/products/search`, `/rest/basket/:id`, `/rest/user/data-export`, `/rest/chat` |
| `/b2b/v2/*` | B2B API | `/b2b/v2/orders`; API docs mounted at `/api-docs` |
| Upload/profile/special routes | File upload, profile pages, code-training, web3, assets and operational endpoints | `/file-upload`, `/profile/image/*`, `/profile`, `/snippets/*`, `/metrics` |

“Middleware” is code that runs before a route handler. Here it parses bodies, logs requests, collects metrics, serves static files, and—on selected paths—requires a valid JWT or a role before the handler runs. Relevant registration and ordering are in `reference/juice-shop/server.ts`.

## How frontend and backend communicate

### Standard HTTP data flow

1. An Angular component calls an Angular service. For example, `product.service.ts` calls `/api/Products` and `/rest/products/search`; `basket.service.ts` calls basket and checkout endpoints.
2. Angular `HttpClient` sends the request to `environment.hostServer`, which is `http://localhost:3000` in the inspected development environment file.
3. `RequestInterceptor` adds `Authorization: Bearer <token>` when a token is in browser local storage, and adds `X-User-Email` when stored. See `frontend/src/app/Services/request.interceptor.ts`.
4. Express runs common middleware and any path-specific authorization middleware, then invokes a generated resource handler or a route function.
5. The handler reads/writes Sequelize models, MarsDB collections, files, or configured integrations and returns JSON, a file/redirect, or a streamed response.
6. The Angular service maps the response for the component to display.

### Authentication flow

**Verified login sequence:**

1. The login component calls `UserService.login()`, which posts credentials to `/rest/user/login`.
2. `routes/login.ts` locates an authenticated user, ensures a basket exists, creates a JWT, records the token in the in-memory `authenticatedUsers` map, and returns `token`, `bid` (basket ID), and email.
3. `login.component.ts` stores the token in local storage and also writes a `token` cookie; it stores the basket ID in session storage. Its 2FA path temporarily stores a TOTP token and navigates to the 2FA screen.
4. On later requests, the HTTP interceptor adds the bearer token. On the server, `verify.jwtChallenges()`, `updateAuthenticatedUsers()`, `isAuthorized()`, `appendUserId()`, and role checks are applied according to the route. See `server.ts` and `lib/insecurity.ts`.

The Angular guards in `app.guard.ts` provide client-side navigation control. They should be understood as a user-interface control; source inspection shows server-side middleware is also used for selected protected endpoints.

### Data retrieval and persistence

- **Catalog and relational records:** generated `/api` resources use Sequelize models over SQLite. Product and user service examples are in `frontend/src/app/Services/product.service.ts` and `user.service.ts`.
- **Baskets/orders:** basket retrieval uses `routes/basket.ts`; checkout in `routes/order.ts` reads basket/products from SQLite, writes a PDF into `ftp/`, changes relational rows such as inventory/wallet data, and inserts an order into the MarsDB collection.
- **Reviews:** handlers under `routes/*ProductReviews*.ts` use the MarsDB reviews collection.
- **Startup data:** `server.start()` calls `sequelize.sync({ force: true })` then `data/datacreator.ts`, which populates relational and MarsDB data from configuration/static data.

### Other communications

- **Socket.IO:** after the HTTP server starts, `registerWebsocketEvents()` attaches Socket.IO. The browser `SocketIoService` connects using the configured host. This is used for notifications and challenge-related events.
- **LLM chat:** `/rest/chat` returns `text/event-stream` data. It uses an OpenAI-compatible client pointed at the configured `application.chatBot.llmApiUrl`; default config is `http://localhost:11434/v1`.
- **Google user info:** `UserService.oauthLogin()` issues a browser request to `https://www.googleapis.com/oauth2/v1/userinfo`.
- **Web3:** frontend and backend include web3-related pages/endpoints (`/rest/web3/*`), but the concrete blockchain provider/runtime configuration was not established in this review.

## Authorization structure

**Verified roles:** `customer`, `deluxe`, `accounting`, and `admin` are named in `lib/insecurity.ts` and constrained by the User model.

**Verified enforcement patterns:**

- `security.isAuthorized()` is mounted on paths that require JWT validation, such as basket, selected generated resources, 2FA status, passkey credential management, and B2B routes.
- `security.appendUserId()` derives a user ID from authenticated request state for selected routes.
- `security.isAccounting()` is used by accounting order-history and quantity routes.
- A number of endpoint-specific route handlers perform additional checks. Reviewers should trace both the registration in `server.ts` and the handler implementation before drawing conclusions about a business action.

## Security architecture awareness

### Important assets and sensitive-data handlers

| Asset/data type | Why it matters | Primary evidence |
|---|---|---|
| User identity, password-derived values, role, 2FA secret, profile metadata | Account identity and authorization data | `models/user.ts`, `routes/login.ts`, `routes/2fa.ts` |
| JWT key material and session tokens | Enables/represents authenticated state | `encryptionkeys/`, `lib/insecurity.ts`, login/interceptor files |
| Card/payment, address and wallet data | Financial/payment-related and personal data | `models/card.ts`, `models/address.ts`, `models/wallet.ts`, `routes/payment.ts` |
| Orders, order PDFs and reviews | Purchase history and customer content | `data/mongodb.ts`, `routes/order.ts`, `ftp/` |
| Passkey credential public-key material | Authentication credential metadata | `models/passkey.ts`, `routes/passkey.ts` |
| Uploaded files and profile images | User-controlled content written/read by the server | `server.ts`, `routes/fileUpload.ts`, profile upload routes |
| Privacy/export data | A cross-store aggregation of customer data | `routes/dataExport.ts` |
| Configuration/environment secrets | Controls integrations and service behavior | `config/`, `process.env` reads in `routes/chat.ts` and `server.ts` |

### Trust boundaries and external communication points

A **trust boundary** is where data crosses from one party or security context to another and needs careful validation and authorization.

| Boundary | Source-backed description | Review focus for a later authorized phase |
|---|---|---|
| Browser ↔ Express | HTTP input enters parsers, middleware, and route handlers | Request validation, authentication, authorization, error handling |
| SPA storage ↔ HTTP interceptor | Token/email originate in browser storage and are copied into request headers | Token lifecycle and reliance on client-supplied state |
| Express ↔ SQLite/MarsDB | Handlers translate inputs into ORM/collection operations | Query construction, record ownership, transaction/integrity rules |
| Express ↔ filesystem | Upload handlers and order generation write/read project-served paths | File type/path/access controls and generated document exposure |
| Express ↔ LLM provider | Chat messages and tool results cross to an OpenAI-compatible endpoint | Configuration, data minimization, tool authorization, streaming behavior |
| Browser ↔ Google | Browser OAuth helper calls Google user-info endpoint | OAuth token handling and redirect/configuration behavior |
| Browser/Express ↔ Socket.IO | Real-time events cross a persistent connection | Origin, authentication, event authorization |
| Express ↔ Web3 ecosystem | `/rest/web3/*` and client wallet components interact with Web3 concepts | Provider selection, transaction/data validation, wallet boundary |

### Security-critical components for later review

These are priorities for careful code review in a future, explicitly authorized phase—not confirmed issues.

1. `lib/insecurity.ts` and `routes/verify.ts`: central token, identity, role, and authorization behavior.
2. `server.ts`: global middleware order, generated API exposure, route-specific guards, CORS, file/static serving, and error handling.
3. `routes/login.ts`, `routes/2fa.ts`, and `routes/passkey.ts`: credential and authentication workflow.
4. Ownership-sensitive business routes: `routes/basket.ts`, `routes/basketItems.ts`, `routes/order.ts`, `routes/payment.ts`, `routes/address.ts`, `routes/dataExport.ts`, and `routes/orderHistory.ts`.
5. Upload and filesystem handlers: `routes/fileUpload.ts`, `routes/profileImageFileUpload.ts`, `routes/profileImageUrlUpload.ts`, `routes/fileServer.ts`, and `routes/order.ts`.
6. External-integration adapters: `routes/chat.ts`, `frontend/src/app/Services/user.service.ts`, and Web3 routes/services.
