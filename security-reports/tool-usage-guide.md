# Docker Desktop Security Tool Usage Guide

## Purpose and scope

This guide is for your Windows 11, PowerShell, and Docker Desktop lab using OWASP Juice Shop at `reference/juice-shop/`.

It explains how to run:

- **Semgrep** for static application security testing (SAST).
- **Gitleaks** for secret detection.
- **OWASP ZAP** for dynamic application security testing (DAST).

These tools identify items to investigate; they do not prove impact by themselves. Juice Shop intentionally contains insecure training code, so expect alerts. Do not edit source to make a scan “clean,” and do not copy secrets from reports into chat, tickets, commits, or screenshots.

> This is a usage guide only. It does not run any scan and contains no scan results.

## 1. Before you scan

### 1.1 Open PowerShell in the workspace

```powershell
Set-Location 'C:\Projects\DevsSecOps Lab'
$Workspace = (Get-Location).Path
$Source = Join-Path $Workspace 'reference\juice-shop'
$OutputRoot = Join-Path $Workspace 'security-reports\tool-output'
```

The variables make commands easier to read and avoid problems caused by the space in `DevsSecOps Lab`.

### 1.2 Create a timestamped output directory

Run this only when you are ready to scan:

```powershell
$RunId = Get-Date -Format 'yyyyMMdd-HHmmss'
$Output = Join-Path $OutputRoot $RunId
New-Item -ItemType Directory -Force -Path $Output | Out-Null
```

Keep outputs outside `reference/juice-shop/` so scan artifacts do not pollute the application source. Treat Gitleaks JSON/SARIF reports as sensitive, even when you use redaction.

### 1.3 Check Docker Desktop is ready

```powershell
docker version
docker info
```

Both client and server information should appear. If the server section is missing, start Docker Desktop and wait until it reports that the engine is running.

### 1.4 Use `--mount` for Windows paths

This guide uses Docker’s `--mount` syntax rather than `-v`. It is easier to read with Windows paths containing spaces:

```powershell
--mount "type=bind,src=$Source,dst=/src,readonly"
```

For report output, omit `readonly`:

```powershell
--mount "type=bind,src=$Output,dst=/out"
```

Docker Desktop must be allowed to access the drive containing the workspace. The first time a bind mount is used, Docker Desktop may ask for permission.

## 2. Tool comparison

| Tool | Purpose | Looks at | Does not prove |
|---|---|---|---|
| Semgrep | Find code patterns associated with bugs and insecure practices | Source code and supported configuration files, without starting the app | That a finding is reachable, exploitable, or has business impact |
| Gitleaks | Find text that resembles secrets, tokens, credentials, or private keys | Current files and/or Git history | That a match is active, valid, or exposed outside the repository |
| OWASP ZAP | Observe a running web application and flag HTTP/web security concerns | HTTP responses, headers, links, forms, APIs, and optionally active probes | That every route was discovered, authentication worked, or an alert is a confirmed vulnerability |

## 3. Semgrep — SAST

### 3.1 Purpose

Semgrep is a pattern-based static analysis tool. It parses supported languages and applies rules that recognize risky code patterns, for example unsafe database queries, missing authorization checks, or insecure cryptography. It can scan code before the application is compiled or started. Semgrep Community Edition supports terminal, JSON, and SARIF output and can run in Docker. [Semgrep Community Edition](https://semgrep.dev/products/community-edition)

For Juice Shop, start with TypeScript/JavaScript-focused security rule packs. Semgrep does not replace the manual review in `security-reports/manual-review/manual-security-review.md`; use it to locate more places requiring review.

### 3.2 Image and basic commands

Use a pinned image tag in a repeatable lab once you have selected one. `:latest` is convenient for learning but can change behavior over time.

```powershell
$SemgrepImage = 'semgrep/semgrep:latest'
docker pull $SemgrepImage
docker run --rm $SemgrepImage semgrep --version
docker run --rm $SemgrepImage semgrep scan --help
```

### 3.3 First scan: security-audit rules

The following command is an example to run later. It mounts Juice Shop read-only and writes a SARIF report outside the source tree:

```powershell
$SemgrepOut = Join-Path $Output 'semgrep'
New-Item -ItemType Directory -Force -Path $SemgrepOut | Out-Null

docker run --rm `
  --mount "type=bind,src=$Source,dst=/src,readonly" `
  --mount "type=bind,src=$SemgrepOut,dst=/out" `
  $SemgrepImage `
  semgrep scan --config p/security-audit `
  --exclude node_modules --exclude frontend/node_modules `
  --exclude frontend/dist --exclude build `
  --sarif --output /out/semgrep-security-audit.sarif /src
```

Useful rule configurations:

| Option | When to use it |
|---|---|
| `--config auto` | Quick language-aware first pass. |
| `--config p/security-audit` | Broad security-oriented rules; recommended first focused pass. |
| `--config p/owasp-top-ten` | Compare against common OWASP Top 10 categories. |
| `--config p/javascript` | Focus on JavaScript/TypeScript patterns. |
| Multiple `--config` values | Combine carefully; more rules means more results to triage. |
| `--exclude <path>` | Skip dependencies/build artifacts to reduce noise and scan time. |
| `--sarif --output <file>` | Produce SARIF for tools/IDEs that understand the standardized format. |
| `--json --output <file>` | Produce machine-readable JSON for scripts or detailed review. |
| `--error` | Make findings produce a non-zero exit code; use after tuning in CI. |

Generate JSON in a separate run when you need it:

```powershell
docker run --rm `
  --mount "type=bind,src=$Source,dst=/src,readonly" `
  --mount "type=bind,src=$SemgrepOut,dst=/out" `
  $SemgrepImage `
  semgrep scan --config p/security-audit `
  --exclude node_modules --exclude frontend/node_modules `
  --exclude frontend/dist --exclude build `
  --json --output /out/semgrep-security-audit.json /src
```

### 3.4 How to read a Semgrep result

For each result, record:

1. **Rule ID and message** — what pattern matched.
2. **File and line** — where the pattern appears.
3. **Code context** — the surrounding function, caller, input source, and output sink.
4. **Reachability** — can untrusted input reach the code in the actual application path?
5. **Existing controls** — validation, parameterization, authorization, encoding, or framework behavior that may make the alert non-exploitable.
6. **Disposition** — confirmed issue, potential weakness requiring validation, false positive, accepted training behavior, or not applicable.

Example: a Semgrep alert on a raw SQL query should lead you to `routes/login.ts` and the manual-review observation IV-01. Do not label every rule match a vulnerability; determine whether the data is controllable and whether parameterization is absent.

### 3.5 Common Semgrep problems

| Symptom | Likely cause | What to do |
|---|---|---|
| `docker: error during connect` | Docker Desktop engine is not running | Start Docker Desktop; rerun `docker version`. |
| Bind-mount error or empty `/src` | Wrong Windows path, drive not shared, or variable was not set | Echo `$Source`; confirm it exists with `Test-Path $Source`; grant Docker Desktop access to the drive. |
| Cannot write `/out/...` | Output directory does not exist or was mounted read-only | Create `$SemgrepOut`; verify the output mount has no `readonly`. |
| Rule configuration cannot download | Docker has no DNS/internet/proxy access | Check Docker Desktop proxy/DNS configuration; pull the image first; use an approved local rules file if your lab is offline. |
| Too many dependency results | Dependencies/build outputs are included | Add targeted `--exclude` entries; keep a documented exclusion list. |
| Command option differs | Container image version differs | Run `semgrep scan --help` inside the selected image and use that output as the authority for your installed version. |

### 3.6 Limitations

- Semgrep is not a compiler, runtime test, or proof of exploitability.
- Community rules do not cover every framework pattern or business-logic flaw.
- Data flow across frameworks/files can be incomplete depending on the rule/engine.
- It cannot confirm deployment settings such as proxy TLS, network access, or production secrets.
- It does not replace secret scanning, dependency analysis, DAST, or manual authorization testing.

## 4. Gitleaks — secret scanning

### 4.1 Purpose

Gitleaks detects strings that look like credentials, tokens, private keys, or other secrets. It can examine current files or the Git history. Its reports support JSON, CSV, JUnit, SARIF, and template formats, depending on the installed version. The current CLI source documents report path, report format, redaction, and exit-code options. [Gitleaks CLI flags](https://github.com/gitleaks/gitleaks/blob/master/cmd/root.go)

For Juice Shop, findings are expected because the project deliberately contains training secrets and insecure examples. A match still deserves triage: distinguish a test/training value, a public identifier, an invalid/expired secret, and an active credential.

### 4.2 Protect report data

Always use `--redact` for routine scans. It reduces the chance that a report copies secret-like values into the terminal or artifact. Do not add generated Gitleaks reports to Git. If you find a possibly real credential, stop sharing it, restrict access to the report, notify the project owner through the agreed channel, and rotate/revoke it if it is confirmed active.

### 4.3 Image and version check

```powershell
$GitleaksImage = 'zricethezav/gitleaks:latest'
docker pull $GitleaksImage
docker run --rm $GitleaksImage version
docker run --rm $GitleaksImage detect --help
```

### 4.4 Scan the current source tree

This mode inspects the files mounted at `/src`. It is useful for a first pass and does not depend on Git history.

```powershell
$GitleaksOut = Join-Path $Output 'gitleaks'
New-Item -ItemType Directory -Force -Path $GitleaksOut | Out-Null

docker run --rm `
  --mount "type=bind,src=$Source,dst=/src,readonly" `
  --mount "type=bind,src=$GitleaksOut,dst=/out" `
  $GitleaksImage `
  detect --source /src --no-git --redact `
  --report-format sarif --report-path /out/gitleaks-current.sarif
```

For a JSON report, run a separate command with `--report-format json --report-path /out/gitleaks-current.json`.

### 4.5 Scan Git history

Historical secret scanning requires the repository’s `.git` directory. Mount the Juice Shop repository root read-only, not only a source subdirectory:

```powershell
$JuiceShopRepo = Join-Path $Workspace 'reference\juice-shop'

docker run --rm `
  --mount "type=bind,src=$JuiceShopRepo,dst=/repo,readonly" `
  --mount "type=bind,src=$GitleaksOut,dst=/out" `
  $GitleaksImage `
  detect --source /repo --redact `
  --report-format sarif --report-path /out/gitleaks-history.sarif
```

If your image’s help lists `git` and `dir` subcommands rather than `detect`, use the form it documents, for example `git /repo` for history or `dir /src` for a directory. Gitleaks command names have varied between releases; the output of the container’s `--help` is authoritative for the image you pulled.

### 4.6 Important options

| Option | Meaning |
|---|---|
| `--source <path>` | Source directory/repository for the `detect` command. |
| `--no-git` | Scan files as a directory instead of analyzing Git history. |
| `--redact` | Redact reported secret values. Use by default. |
| `--report-format json\|sarif\|csv\|junit` | Select a report format supported by your installed version. |
| `--report-path <path>` | Write a report inside the mounted output directory. |
| `--config <path>` | Use a reviewed custom rule configuration. |
| `--baseline-path <path>` | Suppress already-reviewed findings using a baseline; use sparingly and review it like code. |
| `--exit-code <number>` | Control the exit status when leaks are found; useful only after triage in CI. |

The official project notes that SARIF includes location and rule metadata, and that reports can expose secret snippets; prefer redaction and least-privilege artifact storage. [Gitleaks SARIF implementation](https://github.com/gitleaks/gitleaks/blob/master/report/sarif.go)

### 4.7 How to interpret a Gitleaks result

For each match, inspect locally:

1. **Rule ID** — what type of secret the rule thinks it found.
2. **File/line or commit** — current file versus history changes triage priority.
3. **Context** — is it a real credential, an example/test value, a public identifier, or generated training material?
4. **Exposure** — is it committed, reachable through an artifact, logged, or only local?
5. **Validity** — do not test a credential against an external service unless you have explicit authorization.
6. **Action** — rotate/revoke real secrets; remove from history where appropriate; use narrowly documented allowlists only for reviewed false positives or deliberate lab fixtures.

Do not “fix” Gitleaks by adding broad allowlists or deleting report files without documenting why the match is safe.

### 4.8 Common Gitleaks problems

| Symptom | Likely cause | What to do |
|---|---|---|
| Exit code `1` | Gitleaks normally treats detected leaks as a failing result | Read the report; this is not a Docker failure. Do not ignore it automatically. |
| Report is missing | The report path is not inside a writable mounted directory | Use `/out/<name>.sarif` and confirm `$GitleaksOut` is mounted to `/out`. |
| No history findings | `.git` is not present in the mount or `--no-git` was used | Mount `reference\juice-shop` repository root and omit `--no-git`. |
| `unknown flag` / command | Image version uses a different CLI syntax | Run `detect --help` and adapt to the listed `detect`, `git`, or `dir` command. |
| Secret value appears in output | Redaction was omitted or another log/artifact copied it | Limit report access; redact before sharing; rotate a real exposed secret. |
| Many training values | Juice Shop intentionally includes insecure examples | Triage each category, then maintain a small reviewed baseline/allowlist outside application code if necessary. |

### 4.9 Limitations

- Gitleaks identifies patterns; it does not know whether a secret is valid, active, authorized, or exploitable.
- It can miss custom/internal formats without custom rules.
- It cannot find secrets never committed, only injected at runtime, or protected behind inaccessible repositories.
- A baseline or allowlist can hide a newly relevant secret if not reviewed carefully.
- Redaction reduces exposure but does not turn reports into safe-to-share public files.

## 5. OWASP ZAP — DAST

### 5.1 Purpose

ZAP analyzes a **running** web application through HTTP. It can crawl/spider reachable pages, passively inspect returned responses, and—when explicitly chosen—perform active testing. The ZAP Docker baseline scan spiders for a limited time and completes passive analysis; it does not perform active attacks. [ZAP baseline scan documentation](https://www.zaproxy.org/docs/docker/baseline-scan/)

Use only the local Juice Shop lab you own/control. Never point a ZAP active scan at a public demo instance, a third-party website, or any target without explicit authorization.

### 5.2 Docker networking on Windows 11

If Juice Shop is published to the Windows host on port 3000, ZAP runs in a separate container. Inside the ZAP container, `localhost` means the ZAP container itself, not Windows. Use:

```text
http://host.docker.internal:3000
```

Docker Desktop normally provides `host.docker.internal` for this purpose. If it does not resolve in your environment, inspect Docker Desktop networking settings or run Juice Shop and ZAP on the same user-defined Docker network, then target the Juice Shop container/service name.

Do not start Juice Shop as part of this guide. Before running ZAP later, verify that your own local target is intentionally running and reachable from the host browser.

### 5.3 Image and help

```powershell
$ZapImage = 'ghcr.io/zaproxy/zaproxy:stable'
docker pull $ZapImage
docker run --rm $ZapImage zap-baseline.py -h
docker run --rm $ZapImage zap-full-scan.py -h
```

ZAP’s stable image is updated for ZAP releases and regularly rebuilt with base-image/add-on updates. Pin a known-good tag/digest for reproducible CI later. [ZAP Docker User Guide](https://www.zaproxy.org/docs/docker/about/)

### 5.4 Start with a passive baseline scan

The baseline scan is the safest first DAST step. It crawls for a limited time and passively analyzes responses. It does not send active attack payloads.

```powershell
$ZapOut = Join-Path $Output 'zap'
New-Item -ItemType Directory -Force -Path $ZapOut | Out-Null

docker run --rm -t `
  --mount "type=bind,src=$ZapOut,dst=/zap/wrk" `
  $ZapImage `
  zap-baseline.py `
  -t http://host.docker.internal:3000 `
  -m 2 `
  -r zap-baseline.html `
  -J zap-baseline.json `
  -w zap-baseline.md `
  -I
```

The report filenames are relative to `/zap/wrk`, so they appear in `$ZapOut` on Windows. `-m 2` gives the spider two minutes. `-I` prevents a warning-level alert from making the command fail; use it only for exploratory/manual lab work, not as a way to suppress findings in CI.

Important baseline options from ZAP’s current Docker documentation:

| Option | Meaning |
|---|---|
| `-t <URL>` | Target URL, including `http://` or `https://`. |
| `-m <minutes>` | Spider duration. |
| `-r <file>` | HTML report. |
| `-J <file>` | Full JSON report. |
| `-w <file>` | Markdown report. |
| `-x <file>` | XML report. |
| `-c <file>` | Alert configuration: mark rules as INFO, IGNORE, or FAIL. |
| `-g <file>` | Generate a default alert-configuration file. |
| `-j` | Use the modern spider in addition to the traditional spider. |
| `-n <context>` / `-U <user>` | Load a context and use a defined user for an authenticated scan. |
| `-z "<options>"` | Pass configuration values to ZAP itself. |

### 5.5 Active scans: only after explicit authorization

`zap-full-scan.py` performs active scanning. Active scans send test requests and can change data, create records, trigger workflows, or degrade a target. For this lab, reserve it for a later authorized activity against a disposable local Juice Shop environment.

The command shape is similar to baseline scanning:

```powershell
# Do not run this until your lab activity explicitly authorizes active scanning.
docker run --rm -t `
  --mount "type=bind,src=$ZapOut,dst=/zap/wrk" `
  $ZapImage `
  zap-full-scan.py `
  -t http://host.docker.internal:3000 `
  -r zap-full.html `
  -J zap-full.json
```

Before an active scan, document target ownership, scope, test accounts, reset/rollback plan, stop conditions, expected traffic, and an approved ZAP alert configuration. Never use production credentials in a scanner context file.

### 5.6 Reports and interpretation

Use HTML for a beginner-friendly visual review and JSON for tracking/automation. ZAP report templates also support JSON, HTML, Markdown, XML, PDF, and SARIF formats. [ZAP report templates](https://www.zaproxy.org/docs/desktop/addons/report-generation/templates/)

For each alert, capture:

1. **Alert name and rule ID** — what ZAP observed.
2. **Risk and confidence** — ZAP’s prioritization, not a final severity verdict.
3. **URL, method, parameter and evidence** — exact location and response context.
4. **Authentication state** — anonymous or which approved test account was used.
5. **Manual validation outcome** — confirmed, false positive, duplicate, accepted risk, or needs deeper review.
6. **Source-code connection** — link it to a source file, Phase 2 threat ID, and manual-review observation where relevant.

ZAP only sees routes it discovers or that you explicitly provide. The Juice Shop Angular SPA, hash-based routes, APIs, authentication, and WebSocket behavior mean a baseline spider will not necessarily cover every business workflow. The ZAP API documentation notes that full authenticated coverage requires testing with a logged-in user. [ZAP API documentation](https://www.zaproxy.org/docs/api/)

### 5.7 Common ZAP and Docker Desktop problems

| Symptom | Likely cause | What to do |
|---|---|---|
| `Connection refused` or target unreachable | Juice Shop is not running, wrong port, or ZAP targeted container-local `localhost` | Verify the local lab target in a browser; use `host.docker.internal` for a host-published target. |
| ZAP cannot resolve `host.docker.internal` | Docker Desktop network/DNS configuration issue | Check Docker Desktop networking; use a shared user-defined network and target the app container name. |
| No report files on Windows | Output directory was not mounted to `/zap/wrk` or is not writable | Confirm `$ZapOut` exists and is mounted read/write. ZAP’s Docker troubleshooting guide recommends `/zap/wrk` for generated files. [ZAP Docker troubleshooting](https://www.zaproxy.org/docs/docker/diagnosing-problems/) |
| Scan reports only a few URLs | SPA/API routes were not discovered, crawl time is too short, or no authenticated context was supplied | Increase spider time carefully; provide an approved context/OpenAPI definition in a future authorized activity; do not assume absence of alerts means absence of flaws. |
| 401/403 results | Target needs an approved authenticated context or the route is correctly protected | Do not weaken authentication. Create a dedicated test account/context and document scope before scanning. |
| Scan changes data or creates test records | An active scan was used | Stop the scan, restore/reset the disposable lab if needed, and restrict future work to baseline/passive scanning until explicitly approved. |
| Container exits with alert-related status | ZAP policy treats an alert level as failure | Read the report/config. Use `-g` to generate a config and explicitly set rules to INFO/IGNORE/FAIL after manual review; do not globally ignore warnings. |

### 5.8 Limitations

- ZAP does not see code paths or endpoints it cannot reach/discover.
- Passive baseline scanning does not actively test injection or many authorization flaws.
- Authentication, CSRF flows, SPAs, APIs and WebSockets need extra configuration and test accounts.
- An alert can be a false positive; no alert does not prove security.
- Active DAST may change data or affect availability; it requires stronger scope controls than SAST or secret scanning.

## 6. A safe beginner workflow

When a future lab activity authorizes scanning, use this sequence:

1. Create a fresh timestamped output directory.
2. Run Semgrep on a read-only source mount; save SARIF and/or JSON.
3. Run Gitleaks with `--redact`; protect the output directory.
4. Review and group static findings. Use source context and the manual review before creating an issue record.
5. Start only your local Juice Shop lab when authorized.
6. Run ZAP baseline first; save HTML and JSON reports.
7. Validate findings manually with minimal, non-destructive evidence. Do not exploit training challenges beyond the approved scope.
8. Classify each result: confirmed issue, potential weakness requiring validation, false positive, duplicate, accepted training fixture, or unable to determine.
9. Record the command, image tag/digest, time, target, scope, tool version, report path, and manual-validation decision.
10. Only after triage, define CI failure thresholds and approved suppressions/baselines.

## 7. Manual validation checklist

Use this checklist for a single scanner result:

1. Confirm the report’s path and line still match the checked-out source revision.
2. Read the whole function and its callers, not only the highlighted line.
3. Identify the input source, transformation/validation, sensitive sink, and output.
4. Compare against `threat-model/security-requirements.md` and `threat-model/stride-threat-model.md`.
5. Identify existing controls: parameterized query, schema validation, authorization, ownership predicate, output encoding, rate limit, or network restriction.
6. Decide whether the scanner result is a **finding hypothesis**, not a final conclusion.
7. If runtime validation is authorized, use the smallest safe test against the local disposable lab and record only necessary evidence.
8. Never include raw tokens, password-like values, private keys, or customer-like data in a report.
9. For a confirmed issue, state what the source/runtime evidence proves; do not inflate severity with untested attack chains.
10. Link the final decision to a remediation requirement and regression test.

## 8. Report retention and housekeeping

- Keep raw reports under `security-reports/tool-output/<RunId>/` and do not commit them by default.
- Keep a short Markdown triage note per run with tool version, command, image digest, target/scope, findings count, and decisions. Do not copy secret values into the note.
- Retain SARIF/JSON only where access is restricted; HTML/Markdown reports can also contain sensitive request/response metadata.
- Rotate/remove raw reports according to your lab policy after triage. If a report contains a real credential, restrict access immediately and follow the credential-rotation procedure.
- Pin Docker image digests for repeatable CI. Record the exact image version that generated each report.

## 9. Quick reference

| Need | Recommended first action |
|---|---|
| Find risky TypeScript/JavaScript patterns | Semgrep `p/security-audit`, source mount read-only, SARIF output |
| Find committed/current secret-like strings | Gitleaks `detect --redact`, SARIF output, restricted artifacts |
| Check headers and passive web observations | ZAP `zap-baseline.py` against your local app only |
| Test an authenticated workflow | First create approved test account/context and document scope |
| Actively probe a local lab | Obtain explicit activity authorization and reset/rollback plan first |
| Make CI fail | Only after manual triage, with documented rules/thresholds and small reviewed baselines |
