# OWASP Juice Shop dependency inventory

## Scope and evidence

This is an inventory of the dependency declarations and resolved dependency trees in the local source checkout. It is a factual inventory, not a vulnerability conclusion.

| Evidence | What it establishes |
|---|---|
| `reference/juice-shop/package.json` | Root application name/version, direct runtime and development dependencies, scripts, source repository and supported Node.js range. |
| `reference/juice-shop/package-lock.json` | Root resolved npm tree; lockfile version 3; 1,277 package records. |
| `reference/juice-shop/frontend/package.json` | Separate Angular frontend npm project and its direct dependencies. |
| `reference/juice-shop/frontend/package-lock.json` | Frontend resolved npm tree; lockfile version 3; 825 package records. |

The application is `juice-shop` version `20.5.0`. Its frontend is a distinct npm project named `frontend`, also version `20.5.0`. Therefore, a complete supply-chain review must consider **both** lockfiles. A *direct dependency* is listed in a `package.json`; a *transitive dependency* is installed because another package needs it.

## Direct dependency inventory

### Root runtime dependencies (53)

The root manifest declares 53 runtime dependencies. Version prefixes such as `^` are requested ranges; the exact selected version is recorded in `package-lock.json`.

| Group | Declared packages (manifest version range) |
|---|---|
| AI and authentication | `@ai-sdk/openai-compatible ^2.0.35`, `@simplewebauthn/server ^14.0.3`, `ai ^6.0.116`, `express-jwt 0.1.3`, `jsonwebtoken 0.4.0`, `otplib ^13.4.0` |
| HTTP/server | `compression ^1.8.1`, `cookie-parser ^1.4.7`, `cors ^2.8.5`, `express ^4.22.1`, `express-ipfilter ^1.3.2`, `express-rate-limit ^7.5.1`, `helmet ^4.6.0`, `morgan ^1.10.0`, `socket.io ^4.8.4` |
| Data/files | `file-type ^16.5.4`, `marsdb ^0.6.11`, `multer ^2.4.0`, `pdfkit ^0.11.0`, `sanitize-html 1.4.2`, `sequelize ^6.37.3`, `sqlite3 ^5.1.7`, `unzipper ^0.12.3` |
| Presentation/configuration | `@fontsource/roboto ^5.2.9`, `beercss ^4.0.19`, `config ^3.3.12`, `hbs ^4.2.0`, `i18n ^0.11.1`, `js-yaml ^3.14.0`, `pug ^3.0.3`, `swagger-ui-express ^5.0.1` |
| Other services/utilities | `clarinet ^0.12.6`, `cookieconsent ^3.1.1`, `errorhandler ^1.5.1`, `ethers ^6.16.0`, `finale-rest ^1.2.2`, `hashids ^2.3.0`, `libxml2-wasm ^0.7.1`, `material-icons ^1.13.14`, `notevil ^1.3.3`, `prom-client ^15.1.3`, `proxy-agent ^8.0.2`, `sanitize-filename ^1.6.3`, `semver ^7.6.3`, `serve-index ^1.9.1`, `svg-captcha ^1.4.0`, `winston ^3.16.0`, `z85 ^0.0.2` |

Source: `reference/juice-shop/package.json` lines 102–154 and root package record in `reference/juice-shop/package-lock.json`.

### Root development dependencies (44)

The root manifest declares 44 development dependencies, including `@cyclonedx/cyclonedx-npm`, ESLint, TypeScript, Cypress, NYC, Supertest, `tsx`, test/configuration type packages, and `socket.io-client`. They support building, testing, linting, packaging, and SBOM generation rather than being deliberately shipped as application runtime libraries. See `reference/juice-shop/package.json` lines 155–193.

### Frontend dependencies

The frontend manifest declares 46 runtime dependencies and 16 development dependencies. Its runtime set is centered on Angular 22 (`@angular/* ^22.0.1`), browser WebAuthn, Ethereum/wallet libraries, Socket.IO client, RxJS and UI support libraries. Its development set contains Angular build/test/lint tooling, ESLint/Stylelint and Vitest. See `reference/juice-shop/frontend/package.json` lines 20–85.

## Resolved and transitive relationships

Both npm lockfiles use `lockfileVersion: 3` and contain the resolved package locations, versions, dependency edges, registry `resolved` locations where present, and integrity values where present. The trees contain many more records than the direct manifests (1,277 root records and 825 frontend records), so most packages are transitive.

Examples of verified dependency paths from the scanner/lockfile evidence:

| Resolved package | Relationship assessment |
|---|---|
| `express-jwt@0.1.3` | Direct root dependency (exactly pinned in `package.json`). |
| `jsonwebtoken@0.4.0` | Direct root dependency; the root tree also contains an older `jsonwebtoken@0.1.0` transitively. |
| `compression@1.8.1`, `multer@2.4.0`, `sanitize-html@1.4.2`, `marsdb@0.6.11` | Direct root dependencies. |
| `vite@8.3.0`, `css-what@8.0.0` | Located by Trivy in `frontend/package-lock.json`; not declared as root runtime dependencies. |
| `tar@6.2.1`, `proxy-addr@2.0.7`, `crypto-js@3.3.0` | Located in the root lockfile and require lockfile-path review to identify their immediate parent package before changing them. |

## Package sources

**Verified:** The package manager is npm and the lockfiles store registry resolution/integrity metadata. The source manifest identifies the application repository as `https://github.com/juice-shop/juice-shop.git` (`reference/juice-shop/package.json:26-29`). No private registry setting was found in the inspected manifests or lockfiles.

**Assumption to validate:** The installation environment uses the default npm registry. That is likely for a public project, but registry configuration can also be supplied by user/global `.npmrc` files or CI environment variables, which were outside this source-only assessment.

## Interpretation notes

- A dependency range is not the installed version. Use the corresponding lockfile or scanner report when determining the installed version.
- A transitive dependency can still affect the application, but it is normally remediated by updating its parent dependency rather than editing it directly.
- Development-only packages may still execute in CI/build environments; “dev” does not mean “irrelevant to supply-chain security.”
- This inventory deliberately does not state that any package is vulnerable; scanner-correlated results are documented in [vulnerability-assessment.md](vulnerability-assessment.md).
