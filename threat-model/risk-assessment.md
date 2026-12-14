# Phase 2 Preliminary Risk Assessment

## Method

These are preliminary threat-model estimates, not validated security findings. **Likelihood** estimates how practical a scenario would be if a relevant control failed or proved incomplete; **impact** estimates the consequence to the verified assets. Both use 1–5. Score = likelihood × impact.

| Score | Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

Scores assume the source-level interfaces are reachable as registered and use the default architectural roles. Actual deployment protections, enabled features, users, network exposure and compensating controls were not verified.

| Threat ID | Likelihood | Impact | Score | Level | Justification for preliminary score | Recommended priority |
|---|---:|---:|---:|---|---|---|
| T-01 | 3 | 5 | 15 | High | Tokens are valuable and explicitly stored/propagated in browser and server contexts; signed six-hour JWTs are a visible control. Likelihood is not higher because token theft/replay was not tested. | P1 — validate session design and harden token lifecycle. |
| T-02 | 4 | 5 | 20 | Critical | Public authentication interfaces are high-value and abuse is broadly feasible; only reset/2FA rate limits were observed. Actual login protections were not tested. | P1 — establish authentication abuse controls. |
| T-03 | 4 | 5 | 20 | Critical | The application exposes generated resource APIs and many roles/actions; authorization is route/method dependent. A missed server-side role check could have broad impact. | P1 — create/test an endpoint authorization matrix. |
| T-04 | 3 | 5 | 15 | High | Many user-owned records use identifiers. Some handlers scope by derived user ID, but all paths were not exhaustively validated. | P1 — test object ownership systematically. |
| T-05 | 3 | 4 | 12 | High | Checkout joins basket, pricing, stock, wallet and order stores. Server-side calculations exist, reducing likelihood, but multi-step integrity needs review. | P2 — verify transaction and state-transition integrity. |
| T-06 | 3 | 5 | 15 | High | Exports combine several sensitive stores and payment/address/order data exists. Field exclusions and user filters are visible, but complete coverage is unverified. | P1 — review data minimization and export authorization. |
| T-07 | 3 | 4 | 12 | High | Multiple upload/parser/serving paths cross into storage. Type/size controls exist but content-processing and serving policy need full review. | P2 — harden and test file lifecycle boundaries. |
| T-08 | 4 | 4 | 16 | High | The server fetches a user-supplied profile-image URL, creating a meaningful outbound-request boundary. Authenticated-user checking exists, but egress controls were not observed. | P1 — constrain server-side outbound fetches. |
| T-09 | 4 | 5 | 20 | Critical | The source includes dynamic query/evaluation/parser-adjacent paths. Injection classes can affect confidentiality, integrity and privilege; safety of every sink was not validated. | P1 — conduct authorized code review and remediation planning of input-to-sink paths. |
| T-10 | 4 | 4 | 16 | High | Chat streaming, parsing, uploads, exports and database calls can consume resources. Some limits/timeouts exist, but coverage is partial by inspection. | P2 — add layered capacity and abuse controls. |
| T-11 | 3 | 4 | 12 | High | The LLM can call server-side tools and exchange data with a configured external provider; visible ownership checks reduce some impact. Enabled runtime configuration is unknown. | P2 — apply least privilege and external-data safeguards. |
| T-12 | 3 | 3 | 9 | Medium | Socket events form a separate input channel. An origin setting is visible, while identity/event controls require deeper review. | P3 — add/verify authenticated event policy. |
| T-13 | 3 | 4 | 12 | High | Metrics, docs, logs and filesystem-backed routes are explicitly exposed in source. Actual network gating was not assessed. | P2 — restrict operational interfaces and review outputs. |
| T-14 | 3 | 3 | 9 | Medium | Request logs and aggregate metrics exist, but a full immutable audit design for sensitive business actions was not evident in this review. | P3 — define and protect security audit events. |
| T-15 | 3 | 5 | 15 | High | Key/config/dependency compromise is high impact; the code uses key files, environment variables and multiple dependencies. Repository/CI protections are unknown. | P1 — establish secrets and software-supply-chain controls. |

## Why scores are not findings

No live requests were made and no exploitability was demonstrated. A high or critical preliminary score means the protected asset is important and the architectural path deserves early review; it does not mean successful compromise has been established.
