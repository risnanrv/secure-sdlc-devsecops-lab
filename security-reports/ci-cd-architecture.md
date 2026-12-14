# Secure CI/CD pipeline architecture

## Purpose and scope

This document describes `.github/workflows/security-assessment.yml`. The workflow is an initial, **assessment-only** GitHub Actions pipeline. It retrieves a pinned copy of OWASP Juice Shop, scans it, creates reports, and uploads those reports. It does not install Juice Shop dependencies, run its lifecycle scripts, start the application, deploy software, or modify the Juice Shop source.

## Pipeline architecture

```mermaid
flowchart TD
  A[Push to main / PR to main / manual dispatch] --> B[GitHub-hosted Ubuntu 24.04 runner]
  B --> C[Checkout assessment repository<br/>full Git history]
  C --> D[Gitleaks: assessment repository history]
  D --> E[Checkout Juice Shop at pinned SHA]
  E --> F[Verify checked-out SHA]
  F --> G[Semgrep: source scan]
  F --> H[npm audit: root lockfile only]
  F --> I[Trivy filesystem dependency scan]
  F --> J[Trivy CycloneDX SBOM]
  G --> K[Upload report artifact]
  H --> K
  I --> K
  J --> K
  K --> L{Gitleaks exit code}
  L -->|0| M[Workflow succeeds]
  L -->|non-zero: potential secret or scan error| N[Workflow fails after reports upload]
```

## Triggers, runner, and permissions

| Item | Configuration | Why it matters |
|---|---|---|
| Triggers | Pushes to `main`, pull requests targeting `main`, and `workflow_dispatch` | Scans proposed and merged changes, with a manual option. |
| Runner | GitHub-hosted `ubuntu-24.04` | An ephemeral hosted runner reduces persistence risk compared with a long-lived self-hosted runner. |
| Permissions | `contents: read` at workflow and job level | The pipeline only needs repository read access. It cannot write commits, PR comments, packages, deployments, or cloud identities. |
| Credentials | No custom secrets or deployment credentials | Scanner configuration does not use tokens beyond the read-only GitHub-provided checkout context. |

## Source retrieval

The assessment repository is checked out first with `fetch-depth: 0` and `persist-credentials: false`. Full history is required for the Gitleaks Git-history scan. Juice Shop is then checked out separately from `juice-shop/juice-shop` into `reference/juice-shop/` at commit `9fdb1f8f09d13bf12b18219ace3d8f7c3d77222f`. The next step verifies `git rev-parse HEAD` equals that value.

This matches the local assessment checkout and keeps the Juice Shop source out of this repository: `.gitignore` excludes `reference/juice-shop/`.

## Scanner integration

| Scanner | Input and command intent | Report | Gate policy |
|---|---|---|---|
| Semgrep | Docker-based `p/security-audit` static scan of `/src` only, with build/dependency directories excluded | `security-reports/ci/semgrep-results.json` | Report-only |
| Gitleaks | Docker-based Git-history scan of the assessment repository, before Juice Shop checkout, with `--redact` | `security-reports/ci/gitleaks-results.json` | Blocking, after report upload |
| npm audit | Node 22 container runs `npm audit --package-lock-only --omit=dev --json` at the Juice Shop root | `security-reports/ci/npm-audit-results.json` | Report-only |
| Trivy | Docker-based filesystem vulnerability scan of Juice Shop dependency files | `security-reports/ci/trivy-results.json` | Report-only |
| SBOM | Trivy filesystem command with CycloneDX output | `security-reports/ci/juice-shop-sbom.json` | Informational |

All Juice Shop source mounts are read-only. The report directory is the only scanner write location. `npm audit --package-lock-only` avoids `npm install`, so it does not execute the root `postinstall` script identified in `reference/juice-shop/package.json:56`.

## Failure handling and artifact collection

The scan steps capture and log their exit codes but return control to the workflow. This prevents ordinary findings from stopping later scans. `actions/upload-artifact` uses `if: always()` and uploads `devsecops-security-reports` before the final Gitleaks gate runs.

Gitleaks uses a non-zero result for a potential secret match **or** a scanner error. The final gate therefore fails safely only after all reports have been collected. A redacted finding and the job log need human validation to distinguish a genuine secret, false positive, and operational scan problem; do not suppress a result merely to make CI green.

## Important limitations

- The workflow uses versioned scanner image tags, but a production-grade implementation should pin each scanner image to a verified digest and update it through review.
- It does not replace manual review, threat modeling, or runtime testing.
- npm audit covers the root lockfile in this initial workflow; Trivy scans the filesystem and therefore discovers both root and frontend dependency files. Add a distinct frontend npm-audit report in a future revision if separate npm-audit coverage is required.
- `p/security-audit` is a remotely retrieved Semgrep ruleset; scanner availability depends on network access to the approved registry.
- Artifact retention is 14 days. Reports may still contain sensitive file paths and advisory context, so repository/artifact access should remain restricted.
