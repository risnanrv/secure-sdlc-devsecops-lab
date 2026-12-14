# Final DevSecOps Security Assessment Report – OWASP Juice Shop

**Project:** Secure SDLC & DevSecOps Security Assessment Lab  
**Target Application:** OWASP Juice Shop v20.5.0 (`reference/juice-shop/`, Commit `9fdb1f8f09d13bf12b18219ace3d8f7c3d77222f`)  
**Assessment Date:** December 14, 2026  

---

## 1. Executive Summary

### What Application Was Assessed
This assessment evaluated **OWASP Juice Shop (v20.5.0)**, a modern browser-based e-commerce single-page application (Angular 22 frontend) backed by a Node.js/Express 4 API server, SQLite (via Sequelize ORM), MarsDB document collections, and Socket.IO. Because OWASP Juice Shop is an intentionally vulnerable security training application, the weaknesses documented here represent real implementation facts in the assessed codebase rather than unexpected defects in a production system.

### Assessment Activities and Tools Used
Across Phases 1–5, the assessment followed a structured Secure SDLC workflow without modifying the original Juice Shop source code or performing live penetration testing:
- **Architecture & Threat Modeling (Phases 1–2):** Source-level data-flow mapping, asset inventory (`A-01`–`A-15`), STRIDE threat modeling (`T-01`–`T-15`), and security requirements definition (`SR-01`–`SR-18`).
- **Manual Code Review & Automated Scanning (Phase 3):** Targeted manual review across 8 security domains, SAST with **Semgrep** (`p/security-audit`), secret scanning with **Gitleaks**, and passive DAST with **OWASP ZAP (2.17.1)**.
- **Software Supply Chain & SBOM Analysis (Phase 4):** Dependency inventory and vulnerability correlation using **npm audit** and **Trivy**, plus CycloneDX 1.7 SBOM analysis.
- **CI/CD Security Review (Phase 5):** Static security review of the implemented GitHub Actions workflow (`.github/workflows/security-assessment.yml`) and proposed build/deployment architectures.

### Most Important Validated Findings
After deduplicating overlapping scanner and manual alerts, **10 Confirmed** issues and **9 Potential** weaknesses were identified:
- **Critical Code & Authentication Risks:** Unparameterized SQL queries in login (`F-01`, `routes/login.ts:34`) and product search (`F-02`, `routes/search.ts:23`) allow authentication bypass and database extraction. User profile rendering passes username expressions to `eval()` (`F-03`, `routes/userProfile.ts:65`), enabling server-side code execution. Passwords are stored using unsalted MD5 (`F-04`), and JWT RSA private keys and HMAC secrets are hardcoded in source (`F-05`, `lib/insecurity.ts`).
- **Exposure & Configuration Risks:** Unauthenticated directory listings expose `/ftp`, `/encryptionkeys`, `/support/logs`, and `/infrastructure` (`F-09`); `/metrics` is unauthenticated (`F-08`); CORS allows all origins (`F-06`); and no Content Security Policy (CSP) header is set (`F-07`).
- **Repository Secret-Handling Risk:** An unredacted Gitleaks report (`security-reports/gitleaks/gitleaks-noredact-results.json`) is currently tracked in Git (`F-10`), which risks exposing detected secret strings and will fail the CI Gitleaks gate.

### Major Supply Chain Risks
Juice Shop relies on two separate npm dependency trees (1,277 root lockfile records and 825 frontend lockfile records). Scanners reported **69 vulnerable entries** in `npm audit` (10 Critical, 26 High) and **133 vulnerability records** in Trivy (10 Critical, 55 High) across both lockfiles (`F-17`, `F-18`). Key direct runtime packages with Critical/High advisories include `express-jwt@0.1.3`, `jsonwebtoken@0.4.0`, `sanitize-html@1.4.2`, `compression@1.8.1`, `multer@2.4.0`, `js-yaml@3.15.0`, and `marsdb@0.6.11` (which has a Critical advisory with **no upstream fixed version**). While committed lockfiles and `allowScripts` provide a baseline, `postinstall` executes build scripts during installation.

### CI/CD Security Observations
The implemented GitHub Actions workflow (`.github/workflows/security-assessment.yml`) demonstrates strong least-privilege design: it uses `contents: read`, `persist-credentials: false`, SHA-pinned GitHub Actions, read-only source mounts, and `npm audit --package-lock-only` (avoiding lifecycle-script execution). However, **no GitHub Actions workflow run has been executed yet**, scanner container images use mutable tags rather than immutable SHA256 digests, `npm audit` only covers the root lockfile, and report-only steps lack non-empty output validation (`F-20`, `F-24`).

### Recommended Priorities
1. **Immediate (P1):** Parameterize SQL queries (`F-01`, `F-02`), remove `eval()` (`F-03`), migrate to Argon2id/bcrypt (`F-04`), externalize signing keys (`F-05`), remove `gitleaks-noredact-results.json` from Git (`F-10`), disable sensitive directory listings (`F-09`), enforce server-side authorization/SSRF/rate-limit/session controls (`F-11`–`F-14`), and triage direct runtime CVEs (`F-17`).
2. **Near-Term (P2):** Restrict CORS (`F-06`), add CSP (`F-07`), protect `/metrics` (`F-08`), harden file uploads and error handling (`F-15`, `F-16`), update transitive dependencies (`F-18`), and harden CI/CD digest pinning and report checks (`F-20`).
3. **Planned (P3):** Implement structured security audit logging, encrypt `totpSecret`, require re-authentication for data exports (`F-19`), add `COEP`/`COOP` headers (`F-21`), and formalize scanner suppression baselines (`F-23`).

---

## 2. Assessment Scope

The assessment covered the unmodified `reference/juice-shop/` codebase (v20.5.0, commit `9fdb1f8f09d13bf12b18219ace3d8f7c3d77222f`) and the assessment repository artifacts in `architecture/`, `threat-model/`, `security-reports/`, `supply-chain/`, and `.github/workflows/`.

- **In Scope:** Architecture review, STRIDE threat modeling, manual code review (8 domains), SAST (Semgrep), secret scanning (Gitleaks), passive DAST (OWASP ZAP), SCA (`npm audit`, Trivy), CycloneDX SBOM analysis, and static CI/CD workflow review.
- **Out of Scope:** Active penetration testing, live exploitation, modifying Juice Shop source code, executing GitHub Actions workflows remotely, and inspecting production cloud/host infrastructure.

Full scope details and evidence boundaries are recorded in [assessment-scope.md](assessment-scope.md) and [evidence/evidence-register.md](evidence/evidence-register.md).

---

## 3. Assessment Methodology

The assessment followed a six-phase DevSecOps methodology:
1. **Phase 1 (Architecture):** Source inspection of entry points, middleware, data stores, and trust boundaries.
2. **Phase 2 (Threat Modeling):** Asset valuation (`A-01`–`A-15`), STRIDE mapping (`T-01`–`T-15`), security requirements (`SR-01`–`SR-18`), and 1–5 Likelihood × Impact risk scoring.
3. **Phase 3 (AppSec Testing):** Manual source review paired with Semgrep, Gitleaks, and OWASP ZAP passive baseline scanning.
4. **Phase 4 (Supply Chain):** Lockfile/manifest inventory, `npm audit` and Trivy correlation, software integrity review, and CycloneDX SBOM analysis.
5. **Phase 5 (CI/CD Security):** Static review of `.github/workflows/security-assessment.yml`, secrets handling, build isolation, and deployment design.
6. **Phase 6 (Consolidation):** Deduplication of findings across tools, business-risk scoring, remediation planning, and retest criteria definition.

---

## 4. Application Architecture

OWASP Juice Shop runs as a single Node.js/Express 4 process (`server.ts`, bootstrapped by `app.ts`) listening by default on port `3000`:
- **Frontend:** Angular 22 SPA using hash routing (`/#/path`) and an HTTP `RequestInterceptor` that reads JWTs from browser `localStorage` and attaches `Authorization: Bearer <token>`.
- **APIs:** Auto-generated CRUD endpoints (`/api/*` via `finale-rest`), custom business routes (`/rest/*`), B2B routes (`/b2b/v2/*`), file upload/serving routes (`/file-upload`, `/ftp`, etc.), and operational endpoints (`/metrics`, `/api-docs`).
- **Persistence:** Relational data in SQLite (`data/juiceshop.sqlite`) via Sequelize (22 models) and document collections (`orders`, `reviews`) in in-process MarsDB (`data/mongodb.ts`).
- **Real-Time & External:** Socket.IO server (`registerWebsocketEvents.ts`), optional OpenAI-compatible LLM chat (`/rest/chat`), browser Google OAuth helper, and Web3 endpoints.

See `architecture/application-architecture.md` and `architecture/architecture-diagram.md` for full details.

---

## 5. Security Requirements and Threat Modeling

Phase 2 identified 15 critical assets (`A-01`–`A-15`), 11 trust boundaries (`TB-01`–`TB-11`), 15 STRIDE threat scenarios (`T-01`–`T-15`), and 18 security requirements (`SR-01`–`SR-18`). The highest-priority preliminary threats were:
- `T-02` (Authentication interface abuse, Critical 20)
- `T-03` (Incomplete server-side authorization, Critical 20)
- `T-09` (Injection across dynamic input-to-sink paths, Critical 20)
- `T-08` (Server-side remote image retrieval / SSRF, High 16)
- `T-01` (Session/identity spoofing, High 15)

Phase 3–5 evidence later confirmed multiple source-level realizations of `T-01`, `T-02`, `T-09`, `T-13`, and `T-15`.

---

## 6. Manual Application Security Review

The Phase 3 manual review (`security-reports/manual-review/manual-security-review.md`) evaluated 8 domains across 20 observations:
- **Verified Controls:** RS256 JWT signing with 6-hour expiry (`AU-01`/`SM-01`), TOTP & WebAuthn ceremony checks, server-derived `UserId` via `appendUserId()` (`AZ-01`), card number masking (`SDP-02`), `file-type` magic-byte checks on profile image uploads (`IV-03`), Zod schemas on chat tools (`IV-05`), and selected Helmet headers (`SC-02`).
- **Confirmed Issues:** SQL string interpolation in login (`IV-01` -> `F-01`), unsalted MD5 password hashing (`AU-02` -> `F-04`), hardcoded JWT private key and HMAC secret (`SDP-01` -> `F-05`), wildcard CORS (`SC-01` -> `F-06`), and unauthenticated `/metrics` (`SC-03` -> `F-08`).
- **Potential Weaknesses:** Extension-only check in `fileUpload.ts` (`IV-02` -> `F-15`), unvalidated `fetch()` in `profileImageUrlUpload.ts` (`IV-04` -> `F-11`), missing login/registration rate limits (`AU-03` -> `F-14`), incomplete generated REST/basket authorization (`AZ-02`/`AZ-03` -> `F-12`), `localStorage`/cookie session handling (`SM-02`–`SM-04` -> `F-13`), ungated `errorhandler()` (`EH-02` -> `F-16`), exposed directory listings (`SC-05` -> `F-09`), and missing structured audit logs (`SL-02` -> `F-19`).

---

## 7. SAST Assessment

Semgrep (`p/security-audit`) reported **69 findings** (20 `ERROR`, 46 `WARNING`, 3 `INFO`) and **87 scan/parse errors** (`security-reports/semgrep/semgrep-results.json`).

Triage separated core application issues from non-production training/test noise:
- **Actionable Core Application Alerts:**
  - `express-sequelize-injection`: `routes/login.ts:34` (`F-01`) and `routes/search.ts:23` (`F-02`).
  - `eval-detected` / `code-string-concat`: `routes/userProfile.ts:65` (`F-03`) and `routes/captcha.ts:22`.
  - `hardcoded-jwt-secret` / `hardcoded-hmac-key` / `detected-generic-secret`: `lib/insecurity.ts:42,54,150` and `data/static/users.yml:151` (`F-05`).
  - `express-check-directory-listing`: 5 alerts in `server.ts:271,292,296,300,304` (`F-09`).
  - `remote-property-injection`: `routes/currentUser.ts:31` (`F-12`).
  - `express-res-sendfile`: 4 alerts in `fileServer.ts`, `keyServer.ts`, `logfileServer.ts`, `quarantineServer.ts` (`F-15`).
  - `express-open-redirect` (`routes/redirect.ts:18`), `template-explicit-unescape` (`views/promotionVideo.pug:75`), `unknown-value-with-script-tag` (`routes/videoHandler.ts:71`).
- **Non-Applicable / Training Alerts (`F-23`):** 15 alerts in Juice Shop's upstream `.github/workflows/`, 17 Terraform alerts (`terraform/`, `infrastructure/terraform/`, `codefixes/*.tf`), 6 alerts in `data/static/codefixes/*.ts`, and 3 test JWTs in `*.spec.ts`.

---

## 8. Secret Scanning Assessment

Gitleaks (`security-reports/gitleaks/gitleaks-results.json`, redacted) reported **75 matches** across `reference/juice-shop/`: 60 `generic-api-key`, 12 `jwt`, and 3 `private-key`.
- **Confirmed Secret Material (`F-05`):** `lib/insecurity.ts:21` (`private-key` RSA signing key), `data/static/users.yml:88,151,296` (`generic-api-key`), and `routes/login.ts:64` (training credential).
- **Test & Benign Matches (`F-23`):** 58 matches in `test/` (`test/api/*.test.ts`, `test/cypress/e2e/*.spec.ts`), 6 in `frontend/src/app/*.spec.ts`, and 3 in `frontend/src/app/manage-passkeys/passkey-providers.ts` (public WebAuthn AAGUID identifiers — **False Positive**).
- **Repository Hygiene Issue (`F-10`):** An unredacted report (`security-reports/gitleaks/gitleaks-noredact-results.json`) is tracked in Git (`git ls-files`) and must be purged from repository history.

---

## 9. DAST Assessment

OWASP ZAP 2.17.1 (`security-reports/zap/zap-report.html`, configured via `zap.yaml`) executed a 1-minute passive baseline scan against `http://juice-shop:3000` on `2026-12-14 01:55:51`.
- **Alert Summary:** **0 High**, **2 Medium**, **3 Low**, **4 Informational**, **0 False Positives**.
- **Medium Alerts:**
  1. `Content Security Policy (CSP) Header Not Set` (Systemic) -> `F-07`
  2. `Cross-Domain Misconfiguration` (Systemic) -> `F-06` (corroborates Manual Review `SC-01`)
- **Low Alerts:** `Cross-Origin-Embedder-Policy Header Missing or Invalid` (5), `Cross-Origin-Opener-Policy Header Missing or Invalid` (5) (`F-21`), and `Dangerous JS Functions` (2) (`F-13`).
- **Informational Alerts:** `Modern Web Application`, `Non-Storable Content`, `Storable and Cacheable Content`, `Storable but Non-Cacheable Content` (`F-21`).
- **Coverage Limitation:** ZAP Insights show `100%` of crawled endpoints used `GET` (`80%` `text/html`). No authenticated scan, AJAX spider, or active attack scan was run.

---

## 10. Software Supply Chain Assessment

Correlation of `supply-chain/npm-audit.json` and `supply-chain/trivy-vulnerability-report.json` across root (53 runtime, 44 dev; 1,277 lockfile records) and frontend (46 runtime, 16 dev; 825 lockfile records) yielded:
- **Scanner Totals:** `npm audit` reported **69 vulnerable entries** (10 Critical, 26 High, 31 Moderate, 2 Low) in the root tree. Trivy reported **133 package–vulnerability records** (10 Critical, 55 High, 58 Medium, 10 Low) across both lockfiles, with 32 overlapping package names.
- **Direct Runtime Risks (`F-17`):** `express-jwt@0.1.3` (`CVE-2020-15084`), `jsonwebtoken@0.4.0` (`CVE-2015-9235`), `marsdb@0.6.11` (`GHSA-5mrr-rgp6-x4gr` Critical, **no fixed version**), `sanitize-html@1.4.2` (`CVE-2022-25887`), `compression@1.8.1`, `multer@2.4.0`, and `js-yaml@3.15.0`.
- **Transitive & Frontend Risks (`F-18`):** `tar@6.2.1` (Critical), `crypto-js@3.3.0` (Critical), `proxy-addr@2.0.7` (Critical), `handlebars@4.7.9` (Critical), `ws`, `undici@5.29.0`, and `vite@8.3.0` (frontend build).
- **Software Integrity Controls:** Both projects commit npm lockfile v3 files with tarball integrity hashes, `engines.node` (`22 - 26`), and `allowScripts` (`sqlite3`, `esbuild`, `cypress`). However, root `postinstall` executes build scripts, and `.npmrc`/registry provenance policies were not available for inspection.

---

## 11. SBOM Analysis

The CycloneDX 1.7 SBOM (`supply-chain/juice-shop-sbom.json`, generated by Trivy `0.77.0` on `2026-12-14T02:28:07+00:00`) inventories **1,105 components** (1,103 libraries, 2 applications) and **1,106 dependency entries**.
- **Strengths:** Captures package names, versions, PURLs (for 1,103/1,105 components), and `dependsOn` relationships in standard CycloneDX JSON.
- **Metadata Gaps (`F-22`):** All 1,105 components lack cryptographic hashes and external references; 13 lack licence metadata; 2 application entries lack version/PURL; and the `vulnerabilities` array is empty (confirming it is an inventory-only SBOM, not a VEX/vulnerability-enriched SBOM).

---

## 12. CI/CD Security Assessment

Static review of `.github/workflows/security-assessment.yml` identified strong baseline controls alongside targeted hardening opportunities:
- **Implemented Controls:** `ubuntu-24.04` hosted runner; workflow/job `contents: read`; `persist-credentials: false`; SHA-pinned `actions/checkout` and `actions/upload-artifact`; Gitleaks history scan (`--redact`) before Juice Shop checkout; pinned Juice Shop commit verification (`git rev-parse HEAD`); read-only source mounts; `npm audit --package-lock-only --omit=dev` (no lifecycle script execution); and `always()` artifact upload before the final blocking Gitleaks gate.
- **Identified Gaps (`F-20`, `F-24`):**
  1. **No Execution Evidence:** The workflow has not been executed on GitHub Actions; no runner logs or `devsecops-security-reports` artifacts exist.
  2. **Mutable Container Tags:** Scanner images (`semgrep:1.189.0`, `gitleaks:8.30.0`, `node:22-bookworm-slim`, `trivy:0.77.0`) use tags rather than immutable SHA256 digests.
  3. **Silent Failure Risk:** Report-only steps capture exit codes but do not verify that non-empty JSON reports were produced.
  4. **Frontend `npm audit` Gap:** `npm audit` runs only at the Juice Shop root, omitting `frontend/package-lock.json` (which is only covered by Trivy).

---

## 13. Consolidated Security Findings

Twenty-four consolidated items (`F-01`–`F-24`) were registered in [security-findings-register.md](security-findings-register.md):
- **Confirmed (10):** `F-01` (Login SQLi), `F-02` (Search SQLi), `F-03` (Profile `eval()` RCE), `F-04` (Unsalted MD5), `F-05` (Hardcoded JWT/HMAC/Credentials), `F-06` (Wildcard CORS), `F-07` (Missing CSP), `F-08` (Unauthenticated `/metrics`), `F-09` (Exposed Directory Listings), `F-10` (Unredacted Gitleaks Report in Git).
- **Potential (9):** `F-11` (SSRF in Profile Image URL), `F-12` (Incomplete REST/Basket Authorization & `fields` Exposure), `F-13` (Session Storage/Cookie Flags/No Revocation), `F-14` (Missing Login/Registration Rate Limits), `F-15` (Permissive Upload Check & `sendFile`/Parsers), `F-16` (Ungated `errorhandler()` & Verbose Errors), `F-17` (Direct Runtime Dependency CVEs), `F-18` (Transitive/Frontend Dependency CVEs), `F-19` (Audit Logging/Plaintext TOTP/Export Controls).
- **Informational (3):** `F-20` (CI/CD Hardening), `F-21` (`COEP`/`COOP` & Cache Headers), `F-22` (SBOM Metadata Gaps).
- **False Positive / Not Applicable (2):** `F-23` (Test Fixtures, Challenge Snippets, Upstream CI, Public AAGUIDs), `F-24` (Unexecuted CI & Unverified Runtime Controls).

---

## 14. Risk Prioritization

Applying the Phase 2 `Likelihood × Impact` (1–5) scale in [risk-prioritization.md](risk-prioritization.md):
- **Critical (17–25):** `F-01` (25), `F-02` (25), `F-03` (20), `F-04` (20), `F-05` (20).
- **High (10–16):** `F-09` (16), `F-11` (16), `F-14` (16), `F-12` (15), `F-17` (15), `F-10` (12), `F-13` (12), `F-06` (12), `F-07` (12), `F-08` (12), `F-15` (12).
- **Medium (5–9):** `F-16` (9), `F-19` (9), `F-18` (8), `F-20` (6).
- **Low (1–4):** `F-22` (4), `F-21` (2), `F-23` (1).
- **Assessment Gap (N/A):** `F-24`.

---

## 15. Remediation Recommendations

All application, dependency, and deployment remediations in [remediation-plan.md](remediation-plan.md) are **proposed recommendations**; no source code changes were made to `reference/juice-shop/`:
- **P1 (Immediate):** Parameterize SQL queries (`F-01`, `F-02`), remove `eval()` (`F-03`), adopt Argon2id/bcrypt (`F-04`), externalize signing keys (`F-05`), purge `gitleaks-noredact-results.json` from Git (`F-10`), disable sensitive directory listings (`F-09`), enforce SSRF allowlists (`F-11`), add login/registration rate limits (`F-14`), implement endpoint authorization matrix (`F-12`), harden session cookies/revocation (`F-13`), upgrade direct runtime CVEs and replace `marsdb` (`F-17`), and execute the CI workflow (`F-24`).
- **P2 (Near-Term):** Restrict CORS (`F-06`), deploy CSP (`F-07`), isolate `/metrics` (`F-08`), harden upload magic-byte/parser limits (`F-15`), gate `errorhandler()` (`F-16`), update transitive/frontend dependencies (`F-18`), and pin CI image digests + add frontend `npm audit` + enrich SBOMs (`F-20`, `F-22`).
- **P3 (Planned):** Implement structured audit logging, encrypt `totpSecret`, add export re-authentication (`F-19`), configure `COEP`/`COOP` (`F-21`), and maintain reviewed scanner suppression baselines (`F-23`).

---

## 16. Retesting Strategy

No finding is marked remediated. [retest-validation-plan.md](retest-validation-plan.md) defines per-finding validation procedures, expected secure outcomes, required artifacts (e.g., clean Semgrep/Gitleaks/Trivy outputs, passing negative authorization/SQLi/SSRF integration tests, updated ZAP header checks, and GitHub Actions run logs), and closure criteria.

---

## 17. Assessment Limitations

1. **Intentional Training Application:** Juice Shop contains deliberate vulnerabilities; findings reflect source-code reality but do not represent an unintended production defect.
2. **No Live Exploitation or Code Modification:** Per lab constraints, no active penetration testing was performed and no fixes were applied.
3. **Passive DAST Only:** ZAP crawled only unauthenticated `GET` endpoints for 1 minute; authenticated SPA workflows and `POST`/`PUT`/`DELETE` APIs remain dynamically untested.
4. **No CI Execution Evidence:** `.github/workflows/security-assessment.yml` was reviewed statically; no GitHub Actions run has been executed.
5. **Unverified Runtime Environment:** TLS, reverse proxies, WAFs, host permissions, `.npmrc` policies, and GitHub repository/organization settings were outside the workspace.

---

## 18. Conclusion

This assessment consolidated architecture analysis, STRIDE threat modeling, manual code review, SAST, secret scanning, passive DAST, supply-chain/SBOM analysis, and CI/CD security review for OWASP Juice Shop v20.5.0. It establishes **10 Confirmed** and **9 Potential** security issues—led by Critical SQL injection (`F-01`, `F-02`), `eval()` code injection (`F-03`), unsalted MD5 hashing (`F-04`), hardcoded signing keys (`F-05`), and unmaintained/vulnerable direct dependencies (`F-17`)—alongside **1 repository secret-handling issue** (`F-10`) and actionable CI/CD hardening steps (`F-20`, `F-24`). Executing the CI pipeline, scrubbing the unredacted Gitleaks file from Git, and following the prioritized P1–P3 remediation and retest plans provide a clear, evidence-backed path to securing the SDLC.
