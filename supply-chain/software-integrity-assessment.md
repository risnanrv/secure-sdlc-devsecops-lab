# OWASP Juice Shop software integrity assessment

## What software integrity means

Software integrity is confidence that the source, packages, and build inputs are the intended ones and have not changed unexpectedly. It is different from vulnerability status: an authentic package can still contain a known vulnerability.

## Evidence and assessment

| Area | Evidence | Classification | Assessment |
|---|---|---|---|
| Lockfiles | `reference/juice-shop/package-lock.json`, `reference/juice-shop/frontend/package-lock.json` | Verified security control | Both projects have committed npm lockfile v3 files, pinning a reproducible resolved tree rather than relying only on broad manifest ranges. |
| Version declaration | Both `package.json` files | Verified security control | Direct dependencies declare explicit versions/ranges; root uses exact pins for security-sensitive `express-jwt` and `jsonwebtoken`, although old exact versions do not become safe merely because they are pinned. |
| Package integrity metadata | Both lockfiles | Verified security control, with limitation | Lockfiles include npm `integrity` metadata for registry package records. npm can use these hashes to verify downloaded tarballs. This assessment did not perform an install, so it did not verify a live download or npm’s enforcement behavior. |
| Package source traceability | `reference/juice-shop/package.json:26-29`; Git remote | Verified security control | The manifest names the GitHub repository and the checkout remote is `https://github.com/juice-shop/juice-shop.git`. The assessed HEAD was `9fdb1f8f09d13bf12b18219ace3d8f7c3d77222f`. |
| Node runtime boundary | `reference/juice-shop/package.json:194-196` | Verified security control | The root manifest constrains Node.js to `22 - 26`, improving build/runtime consistency. |
| Dependency script allowlist | `reference/juice-shop/package.json:211-215` | Verified security control | `allowScripts` explicitly allows `sqlite3@5.1.7`, `esbuild@0.28.1`, and `cypress@16.2.0`, and disables `@scarf/scarf`. It documents a smaller intended set of lifecycle scripts. |
| Root post-install action | `reference/juice-shop/package.json:56` | Potential risk requiring validation | `postinstall` runs `scripts/install-frontend.mjs` and builds frontend/server artifacts. Lifecycle scripts execute code during install, so the actual installer and CI policy should be reviewed. This is expected project behavior, not a confirmed issue. |
| Release/build input | `reference/juice-shop/package.json:61,77` | Verified security control | `package:ci` prunes dev dependencies and invokes a CycloneDX SBOM command before packaging. |
| Registry trust | Manifests/lockfiles inspected | Unable to determine | No repository-local `.npmrc`, CI registry policy, npm provenance policy, or signing/attestation evidence was supplied. The use of public npm resolution cannot be confirmed as trusted solely from source. |
| Dependency maintenance | Scanner evidence in `supply-chain/*.json` | Potential weakness requiring validation | Several scanner-reported packages have later fixed releases. Actual maintainership cadence and upgrade compatibility need review before calling this a process failure. |

## Lifecycle and build scripts

The root `postinstall` command is:

```text
node scripts/install-frontend.mjs && npm run build:frontend && (npm run --silent build:server || cd .)
```

This means a normal dependency install can execute project-controlled code and build code. The root `package:ci` script uses `npm prune --omit=dev` for root and frontend, generates an SBOM (`cyclonedx-npm --omit=dev`) and invokes `scripts/package.mjs`. These are important review points because CI runners often hold tokens, registry credentials, or publication permissions.

## Integrity conclusions

The committed lockfiles, integrity metadata, Node range, source remote, and explicit script policy are useful verified controls. They reduce accidental dependency drift, but they do not prove that a build is reproducible across all environments, that every registry artifact is trusted, or that lifecycle code is harmless.

Recommended validation outside this source-only phase: check the repository/CI `.npmrc` configuration, verify installations use `npm ci`, protect lockfile changes with review, and establish a documented provenance/attestation policy for release artifacts.
