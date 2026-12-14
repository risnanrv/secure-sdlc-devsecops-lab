# Proposed secure deployment design

## Status and scope

This is a proposed design only. The implemented workflow is assessment-only and has no deployment job, cloud credentials, container build, or environment configuration.

## Recommended separation

```mermaid
flowchart LR
  A[Protected main commit] --> B[Assessment workflow<br/>reports and Gitleaks gate]
  B --> C[Protected build workflow<br/>build once, test, SBOM, checksum]
  C --> D[Immutable artifact or image digest]
  D --> E[Development environment<br/>automated deployment]
  E --> F[Health checks and monitoring]
  F --> G[Production approval]
  G --> H[Production deployment<br/>same artifact digest]
  H --> I[Post-deployment monitoring]
  I --> J[Rollback to prior known-good digest if needed]
```

## Design controls

| Area | Proposed control | Why it matters |
|---|---|---|
| Development environment | Deploy automatically only from protected `main` after the build/security policy passes. | Allows fast feedback without mixing development and production credentials. |
| Production environment | Use a GitHub Environment named `production`, restrict eligible branches/tags, require named reviewers, use a wait timer, and prevent self-review where available. | Adds an approval boundary before production change. |
| Credentials | Prefer short-lived, environment-scoped cloud credentials via OIDC with a narrowly scoped trust policy. Store no long-lived cloud key in repository secrets. | Limits the value and lifetime of a leaked credential. |
| Separation | Keep deployment in a workflow/job separate from pull-request scanning. Do not expose production credentials to pull requests or forks. | Prevents untrusted change code from accessing deployment authority. |
| Container image | Build once in the protected build workflow; publish an immutable digest, generate SBOM/provenance, scan the image, and deploy by digest rather than mutable tags such as `latest`. | Connects the reviewed artifact to the deployed artifact. |
| Image registry | Use a private registry/project, least-privilege push/pull roles, retention controls, and vulnerability rescanning. | Reduces unauthorized image replacement or disclosure. |
| Rollback | Retain a known-good image/artifact digest, use versioned configuration, make database migrations backward-compatible, and document a tested rollback decision. | A fast rollback limits outage and security-change impact. |
| Monitoring | Monitor deployment status, health/readiness checks, error rates, authentication failures, resource use, image digest, and security alerts. Redact secrets/PII from logs. | Detects failed or unsafe release behavior after deployment. |

## Minimal deployment workflow sequence (proposed)

1. A protected branch/tag selects a previously built artifact by immutable digest.
2. The deployment job requests the `development` or `production` environment.
3. GitHub Environment protection rules apply approval and branch restrictions.
4. The job obtains only the environment-scoped short-lived credential it needs.
5. It deploys the selected digest, waits for health checks, and records the deployed SHA/digest.
6. Monitoring runs after deployment. If defined health/security thresholds fail, pause rollout and roll back to the prior known-good digest.

## Beginner guardrails

- Start with development only; do not automate production until build and rollback procedures are tested.
- Never reuse the assessment workflow's read-only token as a deployment credential.
- Never deploy from an unreviewed pull request, a mutable image tag, or a rebuilt working tree.
- Record who approved production, the source SHA, artifact digest, SBOM location, and rollback target.

## Limitations

The target cloud, container platform, registry, environment names, database migration design, monitoring stack, and organizational GitHub plan/settings were not supplied. The design must be adapted and reviewed before implementation.
