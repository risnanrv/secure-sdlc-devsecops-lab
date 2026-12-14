# Phase 5 CI/CD security review summary

## Executive summary

Phase 5 implements an assessment-only GitHub Actions workflow at `.github/workflows/security-assessment.yml`. The requested filename `security.yml` does not exist; this summary reviews the actual workflow. No workflow was run in this phase, so there is no pipeline execution evidence or successful-scan claim.

## Implemented controls

| Area | Implemented control | Evidence |
|---|---|---|
| CI/CD architecture | One GitHub-hosted Ubuntu assessment job retrieves the assessment repository, scans it for secrets, then retrieves Juice Shop at a fixed commit for source/dependency scanning. | `security-assessment.yml:19-76` |
| GitHub Actions security | Push/PR/manual triggers; workflow/job `contents: read`; pinned full-SHA checkout and artifact actions; `persist-credentials: false`. | `:3-25`, `:36-40`, `:63-70`, `:148-153` |
| Security automation | Semgrep, Gitleaks, npm audit, Trivy, and CycloneDX SBOM generation write JSON reports. | `:47-139` |
| Secrets management | Gitleaks scans full assessment-repository history with redaction, before Juice Shop checkout. No GitHub Secrets or custom credentials are referenced. | `:36-60`; [secrets-management-review.md](secrets-management-review.md) |
| Build security | npm audit runs with `--package-lock-only`, so this workflow does not install packages or run Juice Shop lifecycle scripts. | `:97-113`; [build-security-review.md](build-security-review.md) |
| Security gates | Semgrep/npm audit/Trivy are report-only. A final non-zero Gitleaks result blocks after reports upload. | `:79-166` |
| Report collection | `devsecops-security-reports` uploads from `security-reports/ci/` with `always()` and 14-day retention. | `:145-155` |

## Workflow security review

The triggers are `push` to `main`, `pull_request` targeting `main`, and manual dispatch. There is no `pull_request_target`, `workflow_run`, self-hosted runner, dynamic checkout ref, or deployment identity in the reviewed YAML. These are useful boundaries because untrusted pull-request metadata is not interpolated into shell commands.

Source integrity is strong for this lab: Juice Shop is checked out from the official repository at `9fdb1f8f09d13bf12b18219ace3d8f7c3d77222f` and verified with `git rev-parse HEAD`. Scanner containers receive source read-only; reports are the intended output path.

## Proposed improvements (not implemented)

1. Pin Semgrep, Gitleaks, Node, and Trivy container images by reviewed immutable digest, not only tag.
2. Add a post-scan health check that verifies each expected report exists and is non-empty. Current report-only wrappers can log a scanner operational failure without separately failing the job.
3. Add a separate frontend `npm audit --package-lock-only` report. Trivy scans both lockfiles, but npm audit currently scans the root lockfile only.
4. Review the tracking and retention of `security-reports/gitleaks/gitleaks-noredact-results.json`; do not keep genuine secrets in reports/history.
5. Create a separate protected build workflow, then a separately approved deployment workflow using immutable artifacts and short-lived environment credentials.

## Deployment security

No deployment is implemented. The proposed design separates assessment, build, development deployment, and production deployment; it uses GitHub Environment approval/protection, image digests, rollback plans, and monitoring. See [deployment-security-design.md](deployment-security-design.md).

## Pipeline execution evidence

**Unable to determine:** no GitHub Actions run was started or inspected. The existence of YAML and local static checks is not proof that Docker images pull, commands run, reports upload, or GitHub permissions behave as expected in a hosted runner.

## Limitations

- This was a static review of local files, not a remote GitHub configuration review.
- GitHub branch rules, Environment protections, repository visibility, artifact access, secrets, action allowlists, and organization policy were not available.
- Scanner findings remain findings for triage; no exploitability conclusion is made.
- Original Juice Shop source was not changed.

## Recommended next steps

Review the proposed improvements, commit the workflow/documents, run the workflow manually in GitHub, download the artifact, and verify each report is present. Triage any Gitleaks result before adding a narrowly reviewed suppression. Do not proceed to a build or deployment workflow until the separate build-validation process and rollback plan are approved.
