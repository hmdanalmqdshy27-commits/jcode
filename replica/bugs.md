# Bug and risk register

This register distinguishes source-observed risks/reports from reproduced defects. Nothing listed below is marked fixed.

| ID | Severity candidate | Finding | Evidence | Status |
|---|---|---|---|---|
| BUG-001 | Security / high pending reproduction | Caller-controlled provider header can select a provider on the auth-proxy credential GET/refresh path before the grant-provider mismatch check | Source inspection; upstream #2633; fork Issue #2 | Open; regression test required |
| BUG-002 | Security / high pending reproduction | HTTP proxy parses malformed Content-Length as zero and may forward framing headers it does not implement | Source inspection; upstream #2631; fork Issue #2 | Open; regression test required |
| BUG-003 | Reliability / medium | OpenAI OAuth exhaustion heuristic treats all windows >=99% as exhausted without hard-limit evidence | Source inspection; upstream #2657; fork Issue #1 | Open; boundary test required |
| BUG-004 | UX / medium | A dead OpenAI-compatible profile can produce generic errors blaming providers not configured | upstream #2655 | Open; fetch source and reproduce |
| RISK-005 | Privacy / medium, product decision | Anonymous usage telemetry is enabled by default; transcript and OAuth-email telemetry are separate opt-ins | TELEMETRY.md and telemetry-core | Review consent UX; not a confirmed data leak |
| RISK-006 | Cost / medium | Large swarms can increase remote inference cost although process memory use remains efficient | swarm architecture and thin user feedback | Measure before change |
| RISK-007 | Local inference / low-medium | Local model quality/context/tool-call capability varies by model and runtime | provider profiles and model docs | Improve diagnostics; not a defect by itself |
| RISK-008 | Supply chain / ongoing | Existing transitive dependency advisories are triaged in repository security docs | SECURITY_DEPENDENCIES.md | Keep upstream triage current |

## Severity policy

Do not assign a final CVSS or severity before validating reachability, attack preconditions, impact and mitigations. No credentials, secrets or production environments were used during this inspection.
