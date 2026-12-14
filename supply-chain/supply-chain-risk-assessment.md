# OWASP Juice Shop supply-chain risk assessment

## Risk method

Likelihood estimates the chance that a reported package condition can affect a deployment. Impact estimates the potential consequence if the affected code is reachable. Priority is a planning aid, not a statement that an exploit has occurred. All known-vulnerability evidence below comes from `supply-chain/npm-audit.json` and/or `supply-chain/trivy-vulnerability-report.json`.

| Priority | Risk | Evidence | Likelihood | Impact | Assessment and next action |
|---|---|---|---|---|---|
| P1 | Known critical/high findings in direct, server-side packages | `express-jwt@0.1.3`, `jsonwebtoken@0.4.0`, `marsdb@0.6.11`, `sanitize-html@1.4.2`, `compression@1.8.1`, and `multer@2.4.0` are root manifest dependencies and scanner findings. | Medium | High | A direct package can be reachable through application code, but reachability/configuration was not tested. Validate usage paths and upgrade/replacement compatibility first. |
| P1 | No-fix dependency finding | Trivy reports `marsdb@0.6.11` / `GHSA-5mrr-rgp6-x4gr` as critical with no fixed version. | Medium | High | Treat as a design/dependency decision: verify whether affected functionality is used, then replace, isolate, or apply a documented compensating control. |
| P1 | Vulnerable transitive/build tree | Trivy reports critical/high records for `tar@6.2.1`, `crypto-js@3.3.0`, `proxy-addr@2.0.7`, and several `ws` copies. | Medium | High | Identify parent paths and production versus development inclusion. Update supported parents; do not assume transitive means harmless. |
| P2 | Frontend/build dependencies require lifecycle separation | Trivy scans `frontend/package-lock.json` and reports `vite@8.3.0`, `css-what@8.0.0`, and `ws` records. | Medium | Medium | Establish whether Vite is used only for local build/development or deployed; update frontend parents after compatibility review. |
| P2 | Broad declared version ranges can drift when lockfiles are regenerated | Many direct dependencies use `^` ranges in both manifests. | Medium | Medium | Lockfiles control current reproducibility, but upgrades can introduce new versions. Review every manifest/lockfile update together. |
| P2 | Lifecycle-script build risk | Root `postinstall` executes installation/build commands (`package.json:56`); `allowScripts` permits selected package scripts (`:211-215`). | Medium | High | Expected behavior, not a defect. Use protected CI, `npm ci`, least-privilege credentials, and review script changes. |
| P2 | SBOM completeness limitation | 1,105 SBOM components have no hashes/external references; 13 have no licence data. | Low | Medium | Inventory remains useful but is not sufficient provenance evidence. Improve generation/enrichment and archive SBOM with release artifacts. |
| P3 | Registry/provenance controls not evidenced | No supplied local npm registry/attestation policy. | Unable to determine | Medium | Inspect CI and `.npmrc` configuration; establish approved registry and provenance controls. |

## Correlation conclusions

- **Known facts:** npm audit reports 69 vulnerable package entries (10 critical, 26 high, 31 moderate, 2 low). Trivy reports 133 package–vulnerability records across the two lockfiles. Both tools report packages such as `compression`, `express-jwt`, `jsonwebtoken`, `marsdb`, `multer`, `sanitize-html`, `tar`, and `ws`.
- **Tool-only observations:** Trivy alone reports package names including `css-what`, `elliptic`, `messageformat`, and `vite`; npm audit alone reports package names including AI SDK, CycloneDX, TypeScript/ESLint, Cypress-related and other package groups. This difference reflects scanner database/format/scope differences; it is not proof that either scanner is wrong.
- **Potential false positives or non-production findings:** a package might be dev-only, unreachable, behind a configuration path, present only in a frontend build tree, or associated with an advisory whose affected range/path needs rechecking. These cases require manual validation rather than dismissal.

## Risk boundaries

The assessment did not exploit findings, build the application, inspect running containers, verify deployment dependency pruning, or test reachability. Therefore, it identifies package risk and supply-chain process risk—not confirmed application compromise or exploitability.
