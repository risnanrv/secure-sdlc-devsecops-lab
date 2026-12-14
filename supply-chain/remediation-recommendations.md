# Supply-chain remediation recommendations

## Principles

These recommendations do not change the application. Update decisions should be tested for compatibility, reviewed, and made in a controlled branch. A scanner match is a reason to investigate and prioritize—not proof that an application path is exploitable.

| Priority | Recommended control | Reason and evidence |
|---|---|---|
| P1 | Triage direct runtime packages first: `express-jwt`, `jsonwebtoken`, `marsdb`, `sanitize-html`, `compression`, `multer`, `js-yaml`, and `morgan`. | They are declared by the root manifest and appear in one or both reports. The exact package/ID/fix evidence is in `vulnerability-assessment.md`. |
| P1 | Replace, patch, or obtain a maintainer-supported mitigation plan for findings without a fixed version, especially `marsdb`, `hbs`, `notevil`, and `elliptic`. | A missing fixed version in the report means an automatic upgrade cannot be assumed; review application reachability and compatible alternatives. |
| P1 | Update parent packages to remediate transitive critical/high findings, then regenerate lockfiles and retest. | Direct editing of `package-lock.json` is fragile. Examples needing parent-path review include `tar`, `crypto-js`, `proxy-addr`, and `ws`. |
| P1 | Use `npm ci` in controlled CI builds and fail on unexpected lockfile changes. | Both projects have committed lockfiles; `npm ci` uses them as the intended immutable install input. |
| P2 | Require peer review for `package.json`, both lockfiles, `scripts/`, and `.npmrc` changes. | Dependencies and lifecycle scripts are executable supply-chain inputs. Root `postinstall` builds application code. |
| P2 | Restrict package sources to approved registries and document the configured registry in repository/CI policy. | Manifests do not prove the runtime registry/proxy configuration. Use TLS, authenticated registry access where appropriate, and least-privilege tokens. |
| P2 | Preserve and verify npm lockfile integrity metadata; investigate any lockfile `resolved` or `integrity` changes. | Lockfiles carry reproducibility and tarball-integrity information. |
| P2 | Generate a CycloneDX SBOM for each release and archive it beside the deployment artifact. | The existing SBOM is a useful baseline but has no hashes/external references and an empty embedded vulnerability array. |
| P2 | Run scheduled npm audit and Trivy checks against **both** root and frontend dependency trees, with reviewed baselines/suppression records. | Trivy scanned both lockfiles; npm audit report coverage should be confirmed for both before relying on it alone. |
| P3 | Add a dependency review process: owner, business purpose, maintenance status, licence policy, and upgrade plan for each new direct dependency. | The root has 53 runtime dependencies and the frontend 46; small direct-dependency choices create larger transitive trees. |
| P3 | Harden the build environment: short-lived credentials, isolated runners, minimal permissions, protected CI secrets, and logs/artifact retention. | Build/lifecycle scripts and package installation execute code in an environment that may contain credentials. |
| P3 | Seek package provenance/attestation evidence where tooling supports it and protect release tags/artifacts. | Source/lockfile traceability is present; release-attestation policy was not evidenced in the supplied files. |

## Safe remediation workflow

1. Confirm the installed package, advisory identity, affected range and dependency path from the relevant JSON report and lockfile.
2. Determine whether the package is production or build-only and whether the affected functionality is reachable in the intended deployment.
3. Select the smallest supported parent/direct dependency update or a compatible replacement.
4. Review manifest and lockfile diffs; do not hand-edit transitive lockfile entries.
5. Build and run the project’s existing tests in an authorized environment; regenerate SBOM and scanner reports.
6. Record accepted risk only with an owner, rationale, compensating control, and review date.

This assessment intentionally did not perform these updates or run scans.
