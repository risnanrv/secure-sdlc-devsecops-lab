# Phase 5 build security review

## Scope

This review compares the implemented assessment workflow with Juice Shop build metadata. It does not install packages, execute npm scripts, compile code, or create build artifacts.

## Evidence-based assessment

| Area | Classification | Evidence | Assessment |
|---|---|---|---|
| Dependency installation in current workflow | Verified security control | `.github/workflows/security-assessment.yml:97-113` | The workflow uses `npm audit --package-lock-only --omit=dev`; it does not run `npm install` or `npm ci`, so it does not execute application install lifecycle scripts. |
| Lockfile use | Verified security control | `reference/juice-shop/package-lock.json:4`; `frontend/package-lock.json:4` | Root and frontend each have npm lockfile version 3. This fixes the resolved dependency tree more precisely than the broad ranges in the manifests. |
| Node compatibility | Verified security control | `reference/juice-shop/package.json:194-196`; workflow `:31` | Juice Shop declares Node `22 - 26`; the workflow uses a Node 22 image, which is within that range. |
| Root build scripts | Verified fact | `package.json:51-53` | `build` invokes frontend build then TypeScript server build. `build:frontend` changes into `frontend`; `build:server` runs `tsc`. |
| Frontend build script | Verified fact | `frontend/package.json:7-8` | The frontend production build invokes Angular build and then SBOM generation. |
| Install lifecycle scripts | Potential risk requiring validation | `package.json:56`; root lockfile `:16`; both lockfiles contain package records with `hasInstallScript: true` | Root `postinstall` runs `scripts/install-frontend.mjs` and build commands. A routine npm install can therefore execute project and dependency code. This is expected project behavior, not a confirmed compromise. |
| Lifecycle-script declaration | Verified control with limitation | `package.json:211-215` | `allowScripts` names allowed packages (`sqlite3`, `esbuild`, `cypress`) and disables `@scarf/scarf`. Validate the exact npm/client behavior in the intended build environment before treating it as enforcement. |
| Build isolation | Verified security control | workflow `:20-25`, `:85-139` | The assessment runs on a GitHub-hosted Ubuntu runner and mounts source read-only into scanner containers. It does not produce a deployable application build. |
| Build artifact integrity | Potential weakness requiring validation | `package.json:61,77`; Phase 4 SBOM assessment | Packaging/SBOM commands exist, but the current workflow does not build an artifact, calculate a checksum, sign/attest it, or prove a deployment uses the scanned artifact. |
| Build-time secrets | Not applicable to current workflow | entire workflow | No build command or build secret is present. Build-time secret controls remain a proposed design concern for a future build/deploy workflow. |

## Beginner-appropriate build validation process (proposed)

Use a separate, protected build workflow—not this assessment workflow.

1. Check out a reviewed commit and verify the exact SHA.
2. Confirm both lockfiles are committed and match their `package.json` files.
3. Review root/frontend lifecycle scripts and any `hasInstallScript` dependency changes in the pull request.
4. In an ephemeral runner, use the Node version permitted by `package.json`. First use `npm ci --ignore-scripts` to obtain the lockfile-resolved packages without automatically running lifecycle hooks.
5. Run SAST, secret scanning, lockfile audit, and SBOM generation before the build. Resolve or explicitly accept policy-relevant findings.
6. Only after script review, run the explicit build commands in an isolated build job with no production credentials. Use an allowlist for any required native dependency scripts.
7. Run existing tests, capture tool versions, create the artifact once, and calculate a checksum.
8. Attach the SBOM, scan results, checksum, and source SHA to the artifact. A later deployment must consume that exact immutable artifact rather than rebuild from a branch.

## Recommendations

- Keep `npm audit --package-lock-only` in the assessment workflow.
- Add separate frontend npm-audit coverage in a future report-only improvement; Trivy currently covers both lockfiles but npm audit is root-only.
- Do not put registry, cloud, or signing secrets into a pull-request build job.
- For release-quality builds, pin scanner/build images by immutable digest and add artifact provenance/signing after the basic workflow is stable.

## Limitations

This review did not inspect external registry configuration, CI cache behavior, generated build outputs, test outcomes, npm installation behavior, or any deployed artifact.
