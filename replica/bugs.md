# Bug and risk register

This register distinguishes source-observed risks/reports from reproduced defects. Nothing listed below is marked fixed.

| ID | Severity candidate | Finding | Evidence | Status |
|---|---|---|---|---|
| BUG-001 | Security / high pending CI | Caller-controlled provider header could select a provider outside the signed grant on auth-proxy credential GET/refresh paths. Provider-family binding now rejects cross-provider lookup before vault access; same-provider account slots remain supported. | Source baseline and canary regression tests; upstream #2633; fork Issue #2 | Patch committed; draft PR #2658; CI not yet run |
| BUG-002 | Security / high pending CI | HTTP proxy previously accepted malformed/duplicate Content-Length, forwarded Transfer-Encoding and had no body-size bound. It now rejects ambiguous framing, bounds headers/body, strips hop-by-hop headers, and verifies signed tenant grants before reading/allocating request bodies (except the existing summary route). | Source baseline and socket-level regression tests; upstream #2631/#2633; fork Issue #2 | Patch committed; draft PR #2658; CI not yet run |
| BUG-003 | Reliability / medium | OpenAI OAuth exhaustion heuristic treated rounded 99–100% usage as a hard stop even when the provider had not denied the request. The local percentage-only gate has been removed; explicit provider allowance/denial and hard-limit flags remain authoritative. | Source baseline and new boundary tests in the working branch; upstream #2657; fork Issue #1 | Patch committed; draft PR #2661; CI not yet run |
| BUG-004 | UX / medium | A dead OpenAI-compatible profile can produce generic errors blaming providers not configured | upstream #2655 | Open; fetch source and reproduce |
| RISK-005 | Privacy / medium, product decision | Anonymous usage telemetry is enabled by default; transcript and OAuth-email telemetry are separate opt-ins | TELEMETRY.md and telemetry-core | Review consent UX; not a confirmed data leak |
| RISK-006 | Cost / medium | Large swarms can increase remote inference cost although process memory use remains efficient | swarm architecture and thin user feedback | Measure before change |
| RISK-007 | Local inference / low-medium | Local model quality/context/tool-call capability varies by model and runtime | provider profiles and model docs | Improve diagnostics; not a defect by itself |
| RISK-008 | Supply chain / ongoing | Existing transitive dependency advisories are triaged in repository security docs | SECURITY_DEPENDENCIES.md | Keep upstream triage current |

## Severity policy

Do not assign a final CVSS or severity before validating reachability, attack preconditions, impact and mitigations. No credentials, secrets or production environments were used during this inspection.
