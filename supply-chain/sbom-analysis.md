# OWASP Juice Shop SBOM analysis

## Evidence and format

The assessed SBOM is `supply-chain/juice-shop-sbom.json`. It is a **CycloneDX 1.7** JSON SBOM with serial number `urn:uuid:735dd933-099d-4190-b478-7bbc297b9b51`. Its metadata identifies Trivy `0.77.0` (Aqua Security) as the generating tool and records generation time `2026-12-14T02:28:07+00:00`.

An SBOM (*software bill of materials*) is a machine-readable list of software components and their relationships. It helps answer “what software is in this build?”

## Verified content

| Item | Observed value |
|---|---:|
| Components | 1,105 |
| Dependency entries | 1,106 |
| Component types | 1,103 libraries and 2 applications |
| SBOM vulnerability entries | 0 |
| Components with a name | 1,105 |
| Components without a version | 2 |
| Components without a package URL (PURL) | 2 |
| Components without hashes | 1,105 |
| Components without licence data | 13 |
| Components without external references | 1,105 |

Library components include name, version and package identifier data such as `pkg:npm/source-map@0.6.1`. The `dependencies` array records component references and their `dependsOn` relationships, allowing a tool to follow dependency edges. The component count is not a count of source files, and it should not be added to the separate npm lockfile record counts.

## What this SBOM provides

- A snapshot of the 1,105 discovered components at the recorded generation time.
- Package names, versions and PURLs for almost all component entries.
- Dependency relationship information for impact analysis.
- A standard CycloneDX format that can be imported into compatible inventory and vulnerability-management tools.

## Gaps and interpretation

The SBOM has no component hashes or external references, and 13 components have no licence field. Two application-type entries lack version and PURL data. These are **verified SBOM metadata limitations**, not proof that the components are malicious or unlicensed.

The `vulnerabilities` array is empty. This does **not** mean the dependency tree has no known vulnerabilities: the separately generated Trivy vulnerability report contains findings. It means this SBOM document itself is an inventory artifact rather than a vulnerability-enriched SBOM.

An SBOM also does not guarantee that:

- the running deployment matches the SBOM generation inputs;
- every dependency is secure, actively maintained, correctly licensed, or exploitably reachable;
- packages came from a trusted registry at installation time; or
- build and container layers outside the captured package manifests are complete.

Regenerate the SBOM after dependency/build changes and retain it with the matching release artifact. See [software-integrity-assessment.md](software-integrity-assessment.md) for integrity controls and [vulnerability-assessment.md](vulnerability-assessment.md) for the separate scanner findings.
