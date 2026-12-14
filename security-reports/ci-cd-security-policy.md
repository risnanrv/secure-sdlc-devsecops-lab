# CI/CD security policy

## Initial security gates

| Control | Initial policy | Rationale |
|---|---|---|
| Gitleaks | **Blocking** when the command reports potential secrets; no merge until a human validates, removes/rotates genuine secrets, or records a narrowly reviewed false-positive rule/baseline. | Supports SR-16: secrets must not be committed, logged, or exposed. |
| Semgrep | **Report-only** | The existing assessment already has intentional insecure-training patterns. Findings require source/context review before a reliable gate can be set. |
| npm audit | **Report-only** | A dependency advisory does not prove the affected function is reachable or production-shipped. |
| Trivy | **Report-only** | It covers both dependency trees but requires path, scope, and fix validation. |
| SBOM | **Informational artifact** | It records a component inventory; it is not evidence of a secure or reproducible deployed artifact by itself. |

## Secrets management policy

- Do not place credentials, private keys, access tokens, `.env` files, or deployment secrets in Git.
- Do not add secrets to the workflow. This workflow requires only `contents: read`.
- Treat a Gitleaks match as a potential incident: restrict exposure, revoke/rotate genuine credentials, remove the secret from current and historical Git content as appropriate, then document the response.
- Keep Gitleaks reports redacted and restrict artifact access. Do not use `gitleaks-noredact-results.json` as a CI artifact.
- Add a reviewed `.gitleaks.toml` or baseline only for understood false positives. It must not broadly suppress JWT/key/token patterns, especially because the Phase 3 review identified source-embedded signing material in the Juice Shop training application.

## Dependency and build policy

- Review changes to both `package.json` files, both lockfiles, `scripts/`, workflow YAML, and registry configuration together.
- Use `npm ci` only in a separately authorized build/test job after lifecycle-script risk is addressed. This initial assessment job intentionally uses only `npm audit --package-lock-only`.
- Keep the Juice Shop checkout pinned to a reviewed commit SHA. Update that SHA deliberately, refresh Phase 1–4 evidence, and record the reason.
- Regenerate and retain a CycloneDX SBOM for each reviewed source revision or release artifact.
- Triage dependency findings using installed version, advisory range, parent dependency path, production/build scope, reachability, and compatible fixed version. Do not equate “outdated” with “exploitable.”

## Future gate improvements

1. Establish a reviewed Semgrep baseline, then fail pull requests only on new high-confidence findings in changed code.
2. Define vulnerability SLAs (for example, critical direct production dependencies) after validating package reachability and supported upgrade paths.
3. Add root and frontend npm-audit outputs separately, and compare them with Trivy/SBOM results.
4. Pin Docker scanner images by verified immutable digest; review scanner/rule updates on a schedule.
5. Add a protected release workflow with separate environment approvals, artifact provenance/attestations, signing, and least-privilege publication credentials.
6. Protect `main`, require review for workflow/lockfile changes, and limit artifact/report access to authorized collaborators.

## Build and deployment boundaries

This workflow is not a deployment pipeline. It has no cloud identity, no deployment key, no package-publishing permission, and no write access to GitHub contents. If a deployment pipeline is later introduced, it should be separate, use protected environments, immutable artifacts built from a verified commit, short-lived credentials, approval gates, and post-deployment monitoring.
