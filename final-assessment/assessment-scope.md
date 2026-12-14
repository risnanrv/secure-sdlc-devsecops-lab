# Assessment Scope – OWASP Juice Shop DevSecOps Security Assessment

## 1. Assessed System

- **Application:** OWASP Juice Shop (`juice-shop`, version `20.5.0`)
- **Source Reference:** Local read-only checkout at `reference/juice-shop/` pinned to commit `9fdb1f8f09d13bf12b18219ace3d8f7c3d77222f` (`https://github.com/juice-shop/juice-shop.git`).
- **Architecture:** Single Node.js (Express 4) backend serving a compiled Angular 22 single-page application (SPA), SQLite database via Sequelize ORM, MarsDB in-process collections (`orders`, `reviews`), Socket.IO real-time server, filesystem upload/static routes, and optional external integrations (LLM chat, Google OAuth, Web3).
- **Important Context:** OWASP Juice Shop is an intentionally vulnerable security training application. Source-level weaknesses identified in this assessment are real implementation facts in the assessed codebase, but they reflect deliberate training design rather than an unintended defect in a production system.

## 2. Assessment Activities Covered (Phases 1–5)

| Phase | Activity | Primary Artifacts |
|---|---|---|
| Phase 1 | Architecture & Data-Flow Analysis | `architecture/application-overview.md`, `technology-stack.md`, `component-inventory.md`, `application-architecture.md`, `architecture-diagram.md` |
| Phase 2 | Threat Modeling & Security Requirements | `threat-model/asset-inventory.md`, `attack-surface.md`, `trust-boundaries.md`, `stride-threat-model.md` (`T-01`–`T-15`), `security-requirements.md` (`SR-01`–`SR-18`), `risk-assessment.md` |
| Phase 3 | Manual Code Review, SAST, Secret Scanning, and Baseline DAST | `security-reports/manual-review/manual-security-review.md`, `semgrep-results.json`, `gitleaks-results.json`, `zap-report.html`, `zap.yaml` |
| Phase 4 | Software Supply Chain & SBOM Assessment | `supply-chain/dependency-inventory.md`, `npm-audit.json`, `trivy-vulnerability-report.json`, `juice-shop-sbom.json`, `vulnerability-assessment.md`, `sbom-analysis.md`, `software-integrity-assessment.md` |
| Phase 5 | CI/CD Pipeline & DevSecOps Security Design | `.github/workflows/security-assessment.yml`, `ci-cd-architecture.md`, `ci-cd-security-policy.md`, `build-security-review.md`, `secrets-management-review.md`, `deployment-security-design.md` |

## 3. In-Scope vs. Out-of-Scope Boundaries

### In Scope
- Static architecture and data-flow inspection of `reference/juice-shop/`.
- STRIDE threat modeling, asset identification, and preliminary risk scoring.
- Manual security code review across 8 security domains (input validation, authentication, authorization, session management, error handling, security configuration, sensitive data protection, security logging).
- Consolidation and deduplication of existing SAST (Semgrep), secret scanning (Gitleaks), passive DAST (OWASP ZAP), and SCA/SBOM (`npm audit`, Trivy) reports.
- Static security review of `.github/workflows/security-assessment.yml` and proposed build/deployment designs.

### Out of Scope / Not Performed
- **No new penetration testing or active exploitation:** Per lab rules, no active attacks or exploitation were executed.
- **No modification of Juice Shop source code:** `reference/juice-shop/` was preserved unmodified; no fixes were implemented.
- **No live CI/CD execution:** `.github/workflows/security-assessment.yml` was not executed on GitHub Actions; no runner logs or CI artifacts were generated.
- **No production infrastructure review:** Host OS, Docker runtime hardening, TLS/reverse proxy, WAF, `.npmrc` registry policies, and GitHub organization/repository settings were not inspected.

## 4. Assumptions and Limitations

1. **Passive DAST Coverage:** The ZAP baseline scan (`zap-report.html`) crawled only unauthenticated GET endpoints (`100%` GET) for 1 minute; Angular SPA routes, authenticated workflows, and state-changing APIs (`POST`/`PUT`/`DELETE`) were not dynamically tested.
2. **Scanner Output vs. Exploitability:** SAST, secret, and dependency alerts indicate potential issues or known advisories; they do not independently prove runtime reachability or exploitability.
3. **Training Code Context:** Semgrep and Gitleaks flag intentional Juice Shop challenge snippets (`data/static/codefixes/`), unit/E2E test fixtures (`test/`, `*.spec.ts`), and example Terraform/workflow files inside `reference/juice-shop/`. These are separated from core application risks during consolidation.
4. **Unredacted Report Handling:** `security-reports/gitleaks/gitleaks-noredact-results.json` exists and is tracked in Git. Its contents were not printed or exposed in this assessment to adhere to secret-handling rules.
