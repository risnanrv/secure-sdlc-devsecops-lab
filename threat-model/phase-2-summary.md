# Phase 2 Security Requirements and Threat Modeling Summary

## 1. Executive summary

This Phase 2 assessment used the Phase 1 architecture documents and targeted source inspection. It models a single Express-hosted Angular application with generated and custom APIs, JWT-based authentication, SQLite and MarsDB data stores, filesystem operations, Socket.IO, and optional external integrations. It does not include penetration testing, scanning, exploitation, or source changes.

Every threat is a preliminary, source-informed scenario rather than a confirmed vulnerability. Risk scores indicate review priority, not demonstrated exploitability.

## 2. Assets identified

Fifteen assets were catalogued in `asset-inventory.md`. The highest-value groups are credentials/2FA/passkeys (A-01/A-05), sessions and signing material (A-02/A-03), personal/payment data (A-04/A-06), commerce data (A-07 through A-09), databases/files (A-10/A-11), privacy exports/logs (A-12/A-13), and source/configuration/integration credentials (A-14/A-15).

## 3. Attack surfaces identified

The inventory records frontend routes, static assets, generated `/api/*` resources, custom `/rest/*` endpoints, account interfaces, factor enrollment, commerce flows, uploads, filesystem-backed routes, B2B API, Socket.IO, chat, browser OAuth, Web3 and operational endpoints. See `attack-surface.md` for the exact source evidence and endpoint groups.

## 4. Trust boundaries

Eleven boundaries were identified, led by browser-to-Express HTTP (TB-02), browser storage-to-request propagation (TB-03), Express-to-data stores/filesystem (TB-04 to TB-06), and external integrations (TB-07 to TB-10). See `trust-boundaries.md` and the DFD in `threat-model-diagram.md`.

## 5. STRIDE analysis summary

The STRIDE model contains fifteen linked potential threats:

| Category | Threat IDs |
|---|---|
| Spoofing | T-01, T-02, T-12 |
| Tampering | T-04, T-05, T-07, T-09, T-15 |
| Repudiation | T-14 |
| Information Disclosure | T-04, T-06, T-07, T-08, T-09, T-11, T-13, T-15 |
| Denial of Service | T-07, T-08, T-10, T-12 |
| Elevation of Privilege | T-03, T-09, T-11, T-15 |

STRIDE categories can overlap: for example, an untrusted file can pose availability, integrity, and disclosure risks at different points in its lifecycle.

## 6. Highest-priority potential threats

1. **T-02, authentication-interface abuse (Critical, 20):** public account paths protect high-value identity assets.
2. **T-03, incomplete server-side authorization (Critical, 20):** the API has many resource/method/role combinations that require explicit server policy.
3. **T-09, injection across dynamic input-to-sink paths (Critical, 20):** source includes query, parser and evaluator-adjacent flows that need focused review.
4. **T-08, server-side remote image retrieval (High, 16):** a server fetch crosses from user input to an outbound network action.
5. **T-01, session/identity spoofing (High, 15):** browser-propagated tokens represent user identity and warrant lifecycle hardening.

## 7. Security requirements

Eighteen requirements in `security-requirements.md` map directly to the threat IDs. P1 requirements focus on authentication/session design (SR-01/SR-02), server authorization and object ownership (SR-03/SR-04), input-to-sink controls (SR-06), outbound URL restrictions (SR-08), data minimization (SR-09), factor security (SR-10), secrets/supply chain (SR-16/SR-17), and deployment protection (SR-18).

## 8. Uncertainties and assumptions

- No live behavior, network accessibility, TLS/reverse proxy, WAF, host permissions, secret manager, CI/CD pipeline, or runtime configuration was inspected.
- LLM and Web3 features are in code/configuration, but actual providers, keys, chains and reachability were not verified.
- Source includes deliberate training challenges. The threat model deliberately avoids converting code observations into findings without an authorized validation phase.
- Source-level presence of a route/control does not prove that a feature is enabled in the specific lab deployment.

## 9. Recommended areas for further investigation

When a future phase is authorized, prioritize: an endpoint-by-method authorization matrix; object ownership tests; authentication/session lifecycle review; sensitive data/export response review; full upload/download and outbound-fetch lifecycle review; input-to-sink code review; LLM tool-policy review; operational endpoint/deployment hardening; and CI/CD/secrets/dependency governance review.

Do not begin these validation activities under Phase 2 alone.
