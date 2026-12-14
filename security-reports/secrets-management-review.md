# Phase 5 secrets-management review

## Scope and workflow identity

The requested `.github/workflows/security.yml` was not present during review. The reviewed, implemented workflow is `.github/workflows/security-assessment.yml`. This report is a static source review; it did not execute a workflow, access GitHub Secrets, or display detected secret values.

## Findings

| Area | Classification | Evidence | Assessment |
|---|---|---|---|
| Hardcoded credentials in workflow | Verified security control | `security-assessment.yml:27-32,36-166` | No password, private key, API token, or credential-looking value is declared. The fixed Juice Shop SHA, report path, and image references are configuration, not credentials. |
| GitHub token permissions | Verified security control | `:12-13`, `:24-25` | Workflow and job explicitly restrict permissions to `contents: read`. It does not request pull-request write, package write, deployment, attestations, or `id-token: write`. |
| Checkout credential persistence | Verified security control | `:39-40`, `:69-70` | Both checkouts set `persist-credentials: false`, reducing the chance of the checkout token being left in local Git configuration for later steps. |
| Environment variables | Verified security control | `:27-32` | `JUICE_SHOP_COMMIT`, `REPORT_DIR`, and scanner image references are non-secret values. No environment variable is populated from `secrets.*`. |
| GitHub Secrets use | Not applicable to current workflow | Entire reviewed YAML | There is no `secrets.*` expression, custom secret, or deployment credential. This is appropriate for an assessment-only job. |
| Secret scan coverage | Verified security control | `:36-60` | Gitleaks runs against the assessment repository with full Git history (`fetch-depth: 0`) before Juice Shop is cloned. `--redact` reduces exposure of detected values in logs/reports. |
| Secret gate ordering | Verified security control | `:146-166` | Reports upload with `always()` occurs before the final Gitleaks gate. A potential secret cannot stop remaining scans or artifact collection. |
| Log exposure | Potential weakness requiring validation | `:47-60`, `:158-166` | The workflow prints scanner exit codes and Gitleaks is redacted. Semgrep, npm audit, and Trivy output may still expose paths, package names, finding titles, or code context in job logs. Access to Actions logs was not reviewed. |
| Artifact exposure | Potential weakness requiring validation | `:146-155` | The artifact contains scanner JSON and SBOM output for 14 days. Gitleaks is redacted, but Semgrep output can contain source context and all reports can reveal architecture/dependency information. Artifact access follows GitHub repository permissions and no artifact-level access policy is shown in YAML. |
| Existing unredacted local report | Potential weakness requiring validation | `security-reports/gitleaks/gitleaks-noredact-results.json` exists locally | Its filename indicates it may contain unredacted scanner data. The workflow does not upload that path, but the Gitleaks history scan can encounter it if tracked. Verify its Git-tracking status and contents under approved secret-handling procedures; remove/rotate genuine secrets rather than merely suppressing them. |

## Least-privilege conclusion

The implemented workflow follows least privilege for its current purpose: it is read-only, uses a GitHub-hosted runner, has no cloud identity, and contains no deployment or package-publication capability. The scanner containers receive Juice Shop source as read-only mounts (`:53-54`, `:85-86`, `:105-106`, `:121-122`, `:136-137`); only the report directory is writable.

## Beginner-safe recommendations

1. Keep this assessment workflow free of deployment secrets and custom tokens.
2. Restrict repository and artifact access to people who need assessment reports; keep the 14-day retention only if it meets your lab requirements.
3. Treat every Gitleaks result as triage-required. A match can be a false positive or training value, but it must not be silenced without review.
4. Do not upload unredacted secret-scan reports. Use `--redact`, as the workflow already does.
5. If deployment is introduced, create a separate workflow/job with environment-scoped, short-lived credentials rather than adding them here.

## Limitations

GitHub organization settings, repository visibility, actual artifact/log access controls, GitHub Secret values, and previous workflow runs were not available to inspect. No conclusion is made about whether any Gitleaks match is a genuine active credential.
