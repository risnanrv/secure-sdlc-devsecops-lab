# Evidence Register – OWASP Juice Shop DevSecOps Security Assessment

## 1. Purpose

This register inventories all primary project documentation, source-code evidence, scanner outputs, supply-chain artifacts, and CI/CD workflow files reviewed for Phase 6 consolidation. Every statement in the final assessment traces directly to an entry in this register or explicitly documents a gap where evidence is missing.

## 2. Available Evidence Inventory

| Evidence ID | Phase | Artifact Path | Format / Tool | Key Observed Content / Scope | Status |
|---|---|---|---|---|---|
| EV-01 | Phase 1 | `architecture/application-overview.md` | Markdown | Architecture summary: single Node.js/Express process serving Angular 22 SPA on port 3000, SQLite + MarsDB + Socket.IO. | Available |
| EV-02 | Phase 1 | `architecture/technology-stack.md` | Markdown | Verified stack: TypeScript/JS, Angular 22, Express 4, Sequelize/SQLite, MarsDB, Socket.IO, JWT/TOTP/WebAuthn, npm. | Available |
| EV-03 | Phase 1 | `architecture/component-inventory.md` | Markdown | 16 architectural components, input/output flows, and 22 Sequelize model definitions. | Available |
| EV-04 | Phase 1 | `architecture/application-architecture.md` | Markdown | Entry points, `/api/*` (`finale-rest`), `/rest/*`, `/b2b/v2/*`, auth flow, trust boundaries, review priorities. | Available |
| EV-05 | Phase 1 | `architecture/architecture-diagram.md` | Markdown (Mermaid) | Source-verified component and data-flow diagram. | Available |
| EV-06 | Phase 2 | `threat-model/asset-inventory.md` | Markdown | 15 catalogued assets (`A-01` to `A-15`) with CIA ratings and source locations. | Available |
| EV-07 | Phase 2 | `threat-model/attack-surface.md` | Markdown | Enumerated frontend, REST, custom, upload, B2B, WebSocket, chat, OAuth, Web3, and operational endpoints. | Available |
| EV-08 | Phase 2 | `threat-model/trust-boundaries.md` | Markdown | 11 trust boundaries (`TB-01` to `TB-11`) across browser, server, stores, filesystem, and external services. | Available |
| EV-09 | Phase 2 | `threat-model/threat-model-diagram.md` | Markdown (Mermaid) | Data-flow diagram highlighting trust boundaries. | Available |
| EV-10 | Phase 2 | `threat-model/stride-threat-model.md` | Markdown | 15 STRIDE threat scenarios (`T-01` to `T-15`) mapped to assets and source evidence. | Available |
| EV-11 | Phase 2 | `threat-model/security-requirements.md` | Markdown | 18 security requirements (`SR-01` to `SR-18`) prioritized P1–P3 with suggested validation methods. | Available |
| EV-12 | Phase 2 | `threat-model/risk-assessment.md` | Markdown | 1–5 Likelihood × Impact methodology (Low 1–4, Medium 5–9, High 10–16, Critical 17–25) and preliminary threat scores. | Available |
| EV-13 | Phase 2 | `threat-model/phase-2-summary.md` | Markdown | Consolidation of Phase 2 threat model and preliminary priorities. | Available |
| EV-14 | Phase 3 | `security-reports/manual-review/manual-security-review.md` | Markdown | Manual source review across 8 domains (20 observations: IV, AU, AZ, SM, EH, SC, SDP, SL). | Available |
| EV-15 | Phase 3 | `security-reports/tool-usage-guide.md` | Markdown | Docker Desktop / PowerShell instructions for running Semgrep, Gitleaks, and OWASP ZAP. | Available |
| EV-16 | Phase 3 | `security-reports/semgrep/semgrep-results.json` | JSON (Semgrep) | 69 SAST findings (20 `ERROR`, 46 `WARNING`, 3 `INFO`) and 87 scan/parse errors across `reference/juice-shop/`. | Available |
| EV-17 | Phase 3 | `security-reports/gitleaks/gitleaks-results.json` | JSON (Gitleaks, redacted) | 75 secret-scan matches (60 `generic-api-key`, 12 `jwt`, 3 `private-key`) across `reference/juice-shop/`. | Available |
| EV-18 | Phase 3 | `security-reports/gitleaks/gitleaks-noredact-results.json` | JSON (Gitleaks, unredacted) | Unredacted secret-scan output tracked in Git (`git ls-files`). **Not opened/printed to avoid exposing secrets.** | Available (Sensitive) |
| EV-19 | Phase 3 | `security-reports/zap/zap.yaml` | YAML (OWASP ZAP) | ZAP Automation Framework config: 1-minute traditional spider + passive scan against `http://juice-shop:3000`. | Available |
| EV-20 | Phase 3 | `security-reports/zap/zap-report.html` | HTML (OWASP ZAP 2.17.1) | Passive DAST report generated `2026-12-14 01:55:51`: 0 High, 2 Medium, 3 Low, 4 Informational alerts (100% GET). | Available |
| EV-21 | Phase 4 | `supply-chain/dependency-inventory.md` | Markdown | Inventory of root (53 runtime, 44 dev; 1,277 lockfile records) and frontend (46 runtime, 16 dev; 825 lockfile records) dependencies at commit `9fdb1f8f09d13bf12b18219ace3d8f7c3d77222f`. | Available |
| EV-22 | Phase 4 | `supply-chain/npm-audit.json` | JSON (npm audit) | 69 vulnerable package entries (10 Critical, 26 High, 31 Moderate, 2 Low) in root dependency tree. | Available |
| EV-23 | Phase 4 | `supply-chain/trivy-vulnerability-report.json` | JSON (Trivy) | 133 package–vulnerability records (10 Critical, 55 High, 58 Medium, 10 Low) across root and frontend lockfiles. | Available |
| EV-24 | Phase 4 | `supply-chain/juice-shop-sbom.json` | JSON (CycloneDX 1.7 / Trivy 0.77.0) | SBOM generated `2026-12-14T02:28:07+00:00`: 1,105 components (1,103 libraries, 2 applications), 1,106 dependency entries, 0 embedded vulnerabilities. | Available |
| EV-25 | Phase 4 | `supply-chain/vulnerability-assessment.md` | Markdown | Correlation of npm audit and Trivy results across direct and transitive dependencies. | Available |
| EV-26 | Phase 4 | `supply-chain/sbom-analysis.md` | Markdown | Metadata completeness analysis of the CycloneDX SBOM. | Available |
| EV-27 | Phase 4 | `supply-chain/software-integrity-assessment.md` | Markdown | Assessment of lockfiles, integrity hashes, `allowScripts`, `postinstall`, and registry trust. | Available |
| EV-28 | Phase 4 | `supply-chain/supply-chain-risk-assessment.md` | Markdown | Preliminary risk ranking of direct/transitive CVEs, no-fix packages, lifecycle scripts, and SBOM gaps. | Available |
| EV-29 | Phase 4 | `supply-chain/remediation-recommendations.md` | Markdown | Prioritized dependency and supply-chain hardening recommendations. | Available |
| EV-30 | Phase 4 | `supply-chain/supply-chain-summary.md` | Markdown | Phase 4 executive summary. | Available |
| EV-31 | Phase 5 | `.github/workflows/security-assessment.yml` | YAML (GitHub Actions) | Assessment-only CI workflow: Gitleaks on assessment repo, pinned Juice Shop checkout, Semgrep, root `npm audit --package-lock-only`, Trivy vuln + SBOM, artifact upload. | Available |
| EV-32 | Phase 5 | `security-reports/ci-cd-architecture.md` | Markdown (Mermaid) | Architecture and gate design of `security-assessment.yml`. | Available |
| EV-33 | Phase 5 | `security-reports/ci-cd-security-policy.md` | Markdown | Initial CI/CD gate policy, secrets policy, and dependency/build policy. | Available |
| EV-34 | Phase 5 | `security-reports/build-security-review.md` | Markdown | Build security review comparing `security-assessment.yml` with Juice Shop build/lifecycle scripts. | Available |
| EV-35 | Phase 5 | `security-reports/secrets-management-review.md` | Markdown | Static review of workflow permissions, token handling, and unredacted local report risk. | Available |
| EV-36 | Phase 5 | `security-reports/deployment-security-design.md` | Markdown (Mermaid) | Proposed multi-stage deployment architecture (not implemented). | Available |
| EV-37 | Phase 5 | `security-reports/phase-5-summary.md` | Markdown | Phase 5 summary noting absence of live workflow execution evidence. | Available |
| EV-38 | Source | `reference/juice-shop/` (Commit `9fdb1f8f09d13bf12b18219ace3d8f7c3d77222f`) | TypeScript / Angular / YAML | Unmodified local reference checkout of OWASP Juice Shop v20.5.0 (`.gitignore`d from assessment repo). | Available (Read-only) |

## 3. Missing Evidence and Gaps

| Gap ID | Missing / Unavailable Evidence | Impact on Assessment |
|---|---|---|
| GAP-01 | **GitHub Actions Execution Evidence:** No workflow run logs, job status outputs, or downloaded `devsecops-security-reports` CI artifacts exist in the repository (`security-reports/ci/` is absent). | Cannot confirm that `.github/workflows/security-assessment.yml` executes cleanly on GitHub-hosted runners or produces all expected artifacts. |
| GAP-02 | **Authenticated / Active DAST & AJAX Spider Results:** `zap-report.html` reflects a 1-minute passive baseline scan using a traditional spider (`100%` GET requests). No authenticated scan, AJAX spider, or active attack scan was performed. | Dynamic coverage of Angular SPA routes, POST/PUT/DELETE APIs, and injection/authorization flaws is incomplete. |
| GAP-03 | **Frontend `npm audit` JSON Report:** `supply-chain/npm-audit.json` covers the root lockfile (`1,276` dependencies). No separate `frontend/npm-audit.json` exists. | Frontend dependency coverage relies on Trivy (`trivy-vulnerability-report.json`) rather than dual-tool correlation. |
| GAP-04 | **Screenshots / Visual Evidence:** The `screenshots/` directory exists in the workspace root but is empty. | No visual UI or tool execution screenshots are available. |
| GAP-05 | **Runtime / Deployment Environment Configuration:** No production reverse proxy, TLS termination, host firewall, container runtime, `.npmrc` registry policy, or GitHub repository/organization settings (branch protection, environment approvals) were available. | Deployment-dependent controls (e.g., `errorhandler()` behavior, network isolation of `/metrics`, cookie transport security) remain unverified in a live environment. |
| GAP-06 | **Live Exploitation / Penetration Test Proof:** Per project rules, no live penetration test or exploitation was performed. | Findings are validated via source inspection and passive/static/dependency scanner correlation rather than live exploit proof. |
