# Phase 4: software supply chain security assessment summary

## Executive summary

OWASP Juice Shop uses two npm projects: a root Node.js application and a separate Angular frontend. Both have committed npm lockfile v3 files, which is an important reproducibility control. The supplied scanner artifacts report a substantial set of known dependency findings: npm audit reports 69 vulnerable package entries, while Trivy reports 133 package–vulnerability records across root and frontend lockfiles. These are scanner findings, not proof of exploitation or application reachability.

## Inventory overview

- Root `package.json`: 53 runtime and 44 development dependencies.
- Frontend `package.json`: 46 runtime and 16 development dependencies.
- Root lockfile: 1,277 package records; frontend lockfile: 825 package records.
- Source repository evidence: `https://github.com/juice-shop/juice-shop.git`; assessed commit `9fdb1f8f09d13bf12b18219ace3d8f7c3d77222f`.

See [dependency-inventory.md](dependency-inventory.md).

## Vulnerability assessment summary

The most important reported groups to validate first are direct server-side dependencies such as `express-jwt`, `jsonwebtoken`, `marsdb`, `sanitize-html`, `compression`, and `multer`; and transitive critical/high packages such as `tar`, `crypto-js`, `proxy-addr`, and `ws`. `marsdb` has a reported critical advisory without a reported fixed version, requiring a deliberate replacement/mitigation decision. Exact scanner evidence, differences, and manual-validation steps are in [vulnerability-assessment.md](vulnerability-assessment.md).

## Integrity and SBOM

Verified integrity controls include committed lockfiles, npm integrity metadata, a declared Node.js range, a source Git remote, an `allowScripts` configuration, and SBOM generation in the packaging script. The root `postinstall` command executes build code, so CI isolation and script review remain important. The CycloneDX 1.7 SBOM contains 1,105 components and 1,106 dependency entries, but no hashes/external references and no embedded vulnerability entries. See [software-integrity-assessment.md](software-integrity-assessment.md) and [sbom-analysis.md](sbom-analysis.md).

## Priority actions

1. Validate affected dependency paths and production reachability; prioritize direct runtime critical/high findings.
2. Plan compatible updates/replacements, especially for no-fix packages and transitive critical/high findings.
3. Use `npm ci` with protected, reviewed lockfiles in CI; inspect lifecycle-script and registry configuration.
4. Scan both lockfiles routinely, regenerate SBOMs for releases, and retain findings/SBOMs with release artifacts.

## Assessment limitations

No package was installed, updated, or executed for this phase. No vulnerability was exploited, no runtime deployment was inspected, and no registry/CI configuration outside the supplied workspace was validated. The results are limited to the source manifests, lockfiles, Git metadata, SBOM, and supplied npm audit/Trivy JSON reports.
