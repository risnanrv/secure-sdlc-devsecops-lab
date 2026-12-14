# Risk Prioritization – OWASP Juice Shop DevSecOps Security Assessment

## 1. Risk Scoring Methodology

This assessment applies the Phase 2 risk methodology defined in `threat-model/risk-assessment.md`:

$$\text{Risk Score} = \text{Likelihood} \times \text{Impact}$$

- **Likelihood (1–5):** Estimates how practical it is for an attacker or failure condition to trigger the issue given the observed code, exposure, and existing controls (1 = Very Low, 2 = Low, 3 = Moderate, 4 = High, 5 = Very High).
- **Impact (1–5):** Estimates the consequence to confidentiality, integrity, and availability of the Phase 2 assets (`A-01` through `A-15`) if exploited (1 = Negligible, 2 = Minor, 3 = Moderate, 4 = Major, 5 = Severe).
- **Risk Classification:**
  - **17–25:** Critical
  - **10–16:** High
  - **5–9:** Medium
  - **1–4:** Low

> **Important:** Scanner severity (e.g., Semgrep `ERROR`, Trivy `CRITICAL`, ZAP `Medium`) is **not** automatically equated with business risk. Scores reflect code reachability, asset criticality, authentication prerequisites, and compensating controls.

## 2. Prioritized Risk Matrix

| Finding ID | Title | Classification | Likelihood | Impact | Risk Score | Risk Level | Remediation Priority | Justification |
|---|---|---|---:|---:|---:|---|---|---|
| **F-01** | SQL Injection in Authentication Endpoint (`routes/login.ts:34`) | Confirmed | 5 | 5 | **25** | **Critical** | **P1 (Immediate)** | Public, unauthenticated endpoint; direct string interpolation allows trivial authentication bypass and admin account takeover (`A-01`, `A-02`). |
| **F-02** | SQL Injection in Product Search (`routes/search.ts:23`) | Confirmed | 5 | 5 | **25** | **Critical** | **P1 (Immediate)** | Public, unauthenticated GET endpoint; direct interpolation enables UNION-based extraction of all SQLite tables including user credentials (`A-01`, `A-10`). |
| **F-03** | Server-Side Code Injection via `eval()` (`routes/userProfile.ts:65`) | Confirmed | 4 | 5 | **20** | **Critical** | **P1 (Immediate)** | Direct `eval()` of user-controlled `#{...}` username payload leads to Node.js RCE. Likelihood is 4 (not 5) because it requires an authenticated user and `usernameXssChallenge` enabled. |
| **F-04** | Unsalted MD5 Password Hashing (`lib/insecurity.ts:41`, `models/user.ts`) | Confirmed | 4 | 5 | **20** | **Critical** | **P1 (Immediate)** | Fast, unsalted MD5 hashes can be cracked rapidly if leaked (e.g., via `F-02`), leading to widespread account compromise (`A-01`). |
| **F-05** | Hardcoded JWT Private Key, HMAC Secrets & Credentials (`lib/insecurity.ts`, `users.yml`) | Confirmed | 4 | 5 | **20** | **Critical** | **P1 (Immediate)** | Source-embedded RSA private key and HMAC secrets allow anyone with source/repo access (or via `F-09`) to forge valid admin JWTs (`A-02`, `A-03`). |
| **F-09** | Exposed Directory Listings (`/ftp`, `/encryptionkeys`, `/support/logs`, `/infrastructure`) | Confirmed | 4 | 4 | **16** | **High** | **P1 (Immediate)** | Unauthenticated directory browsing exposes encryption keys, logs, and sensitive operational files (`A-03`, `A-11`, `A-13`), compounding `F-05`. |
| **F-11** | Potential SSRF in Profile Image URL Upload (`routes/profileImageUrlUpload.ts`) | Potential | 4 | 4 | **16** | **High** | **P1 (Immediate)** | Authenticated users can trigger outbound server `fetch()` without IP/DNS/scheme allowlists (`T-08`), risking internal network/metadata access. |
| **F-14** | Missing Rate Limiting on Login & Registration (`server.ts:438,633`) | Potential | 4 | 4 | **16** | **High** | **P1 (Immediate)** | Public authentication endpoints lack visible rate-limiting middleware, enabling automated credential stuffing and brute force (`T-02`). |
| **F-12** | Incomplete Server-Side Authorization & Field Exposure (`server.ts`, `basketItems.ts`, `currentUser.ts`) | Potential | 3 | 5 | **15** | **High** | **P1 (Immediate)** | Missing role checks on generated REST routes and unverified object ownership / `fields` query exposure could allow privilege escalation or cross-user data access (`A-04`, `A-07`). |
| **F-17** | Critical/High CVEs in Direct Runtime Dependencies (`express-jwt`, `jsonwebtoken`, `marsdb`, `sanitize-html`, etc.) | Potential | 3 | 5 | **15** | **High** | **P1 (Immediate)** | Direct server-side packages are likely reachable in production; `marsdb` has a Critical advisory with no upstream fix. |
| **F-10** | Unredacted Secret-Scan Report Tracked in Git (`gitleaks-noredact-results.json`) | Confirmed | 3 | 4 | **12** | **High** | **P1 (Immediate)** | Tracked in assessment repo Git history; exposes unredacted secret matches to repository readers and will fail the CI Gitleaks gate. |
| **F-13** | Weak Session Storage, Missing Cookie Attributes & No Revocation | Potential | 3 | 4 | **12** | **High** | **P1 (Immediate)** | `localStorage` token storage + missing `HttpOnly`/`Secure`/`SameSite` attributes + no logout revocation increase session hijacking risk (`A-02`). |
| **F-06** | Permissive Wildcard CORS Policy (`server.ts:183-184`, ZAP) | Confirmed | 4 | 3 | **12** | **High** | **P2 (Near-Term)** | Confirmed in source and ZAP DAST; allows any origin to read CORS-accessible responses, though impact is moderated when bearer tokens are not sent automatically as cookies. |
| **F-07** | Missing Content Security Policy (CSP) Header (ZAP, `server.ts`) | Confirmed | 4 | 3 | **12** | **High** | **P2 (Near-Term)** | Confirmed systemic gap in ZAP; removes browser-side defense-in-depth against XSS and token exfiltration (`F-13`). |
| **F-08** | Unauthenticated Operational `/metrics` Endpoint (`server.ts:714,769`) | Confirmed | 4 | 3 | **12** | **High** | **P2 (Near-Term)** | Directly exposed in source without auth; leaks operational telemetry (`A-13`), though impact is moderate compared to credential/DB compromise. |
| **F-15** | Permissive Upload Extension Check & `sendFile` / Parser Exposure | Potential | 3 | 4 | **12** | **High** | **P2 (Near-Term)** | Extension-only check in `fileUpload.ts` before ZIP/XML/YAML parsing risks DoS or parser abuse if reachable. |
| **F-16** | Ungated `errorhandler()` & Verbose Parser Errors (`server.ts:718-720`) | Potential | 3 | 3 | **9** | **Medium** | **P2 (Near-Term)** | Could leak stack traces/paths in production if `NODE_ENV` or error serialization is not hardened. |
| **F-18** | Critical/High CVEs in Transitive & Frontend Dependencies (`tar`, `crypto-js`, `proxy-addr`, `vite`, etc.) | Potential | 2 | 4 | **8** | **Medium** | **P2 (Near-Term)** | Lower likelihood than direct dependencies because many are build/dev-only (e.g., `vite`) or require specific parent call paths. |
| **F-19** | Insufficient Audit Logging, Unencrypted `totpSecret`, & Export Controls | Potential | 3 | 3 | **9** | **Medium** | **P3 (Planned)** | Reduces forensic/accountability posture (`T-14`) and leaves TOTP secrets unencrypted at rest in SQLite. |
| **F-20** | CI/CD Hardening Opportunities (Image Digests, Health Checks, Frontend `npm audit`) | Informational | 2 | 3 | **6** | **Medium** | **P2 (Near-Term)** | Assessment-only workflow is read-only, limiting immediate impact, but digest pinning and report validation improve pipeline reliability. |
| **F-22** | SBOM Metadata Completeness Limitations (`juice-shop-sbom.json`) | Informational | 2 | 2 | **4** | **Low** | **P2 (Near-Term)** | Missing hashes/external refs reduce provenance utility, though inventory remains valid. |
| **F-21** | Missing `COEP`/`COOP` Headers & Cache-Control Observations (ZAP) | Informational | 1 | 2 | **2** | **Low** | **P3 (Planned)** | Low-impact browser defense-in-depth and informational caching observations. |
| **F-23** | Alerts in Test Fixtures, Challenge Snippets, Upstream CI & Public AAGUIDs | False Positive / N/A | 1 | 1 | **1** | **Low** | **P3 (Suppression/Triage)** | Non-production/training artifacts or public identifiers; requires documented suppression/filtering rules rather than code fixes. |
| **F-24** | Unexecuted CI/CD Workflow & Unverified Runtime Deployment Controls | N/A (Gap) | — | — | — | **N/A** | **P1 (Operational)** | Missing execution evidence (`GAP-01`) and runtime config (`GAP-05`) must be collected before any production sign-off. |
