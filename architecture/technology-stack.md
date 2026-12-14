# Technology Stack

Unless a path begins with `reference/juice-shop/`, source paths in this document are relative to `reference/juice-shop/`.

## Verified technologies

| Area | Technology | Evidence and explanation |
|---|---|---|
| Primary languages | TypeScript and JavaScript | Root and frontend packages declare TypeScript; `app.ts`, `server.ts`, routes, models, and Angular code are TypeScript. See `reference/juice-shop/package.json` and `frontend/package.json`. |
| Frontend framework | Angular 22 | Angular packages are declared at `^22.0.1`; `main.ts` bootstraps `AppComponent`. Angular is the browser UI framework. See `frontend/package.json`, `frontend/src/main.ts`. |
| Frontend UI/tooling | Angular Material, Angular CDK, RxJS, SCSS, ngx-translate | Declared in `frontend/package.json`; Angular Material modules are registered in `main.ts`. |
| Frontend routing | Angular Router with hash routing | `RouterModule.forRoot(routes, { useHash: true })` in `frontend/src/app/app.routing.ts`. |
| Backend runtime | Node.js 22–26 | Root package `engines.node` declares `22 - 26`. |
| Backend framework | Express 4 | `express` is a runtime dependency and `server.ts` creates `express()` and an HTTP server. |
| API styles | Generated REST plus custom Express REST endpoints | `finale-rest` generates `/api/<Model>s` resources; `server.ts` also registers `/rest/*`, `/b2b/v2/*`, `/profile`, uploads, and other endpoints. |
| Relational database | SQLite via Sequelize ORM | `models/index.ts` constructs Sequelize using the `sqlite` dialect and `data/juiceshop.sqlite`. ORM means TypeScript models represent database tables. |
| Document-style data | MarsDB | `data/mongodb.ts` defines in-process `orders` and `posts`/reviews collections. Despite its filename, this inspected code imports `marsdb`, not a MongoDB server driver. |
| Real-time communication | Socket.IO | Server registration in `lib/startup/registerWebsocketEvents.ts`; client has `Services/socket-io.service.ts`. |
| Authentication features | JSON Web Tokens, TOTP, WebAuthn/passkeys | `lib/insecurity.ts`, `routes/2fa.ts`, `routes/passkey.ts`, and package dependencies `jsonwebtoken`, `otplib`, `@simplewebauthn/*`. |
| Configuration | `config` package and YAML | `config/default.yml` holds defaults; backend reads it via `config`. |
| Server-side rendering/templates | Handlebars and Pug are installed; Express view engine is set to Handlebars | `server.ts` sets `hbs`; `package.json` declares `hbs` and `pug`. Their active use beyond the view-engine setting was not fully mapped in this Phase 1 review. |
| Observability | Morgan file logs and Prometheus client | `server.ts` configures Morgan/file rotation and `/metrics`; `routes/metrics.ts` supplies handlers. |

## Package managers and build tools

**Verified package manager:** npm. Both `reference/juice-shop/package-lock.json` and root/frontend `package.json` files are present.

**Verified build path:** root `npm run build` runs `build:frontend` then `build:server`. The frontend uses Angular CLI/build tooling (`ng build`) and outputs to `frontend/dist/frontend`; the backend uses the TypeScript compiler (`tsc`). See root `package.json`, `frontend/package.json`, and `frontend/angular.json`.

**Verified development path:** root `npm run serve` starts `tsx app.ts` concurrently with `ng serve`; the Angular dev server uses `frontend/proxy.conf.json`. In the packaged/default server path, Express serves `frontend/dist/frontend` itself. See root `package.json`, `frontend/angular.json`, and `server.ts`.

## Not inferred

- The source gives a default local HTTP URL (`http://localhost:3000`), but it does not establish how a particular Windows lab instance is deployed or protected in transit.
- Dependencies such as Web3, Google OAuth, and the LLM integration are included in source/configuration. Whether they are enabled and reachable in a particular run requires runtime configuration inspection.
