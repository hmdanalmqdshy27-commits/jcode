# Test plan — JCode evolution

Baseline: `ac93e870127dbe67ce4583a62c7759156e264656`
Status: test plan and regression tests are committed; no new tests have run yet. The available execution container has no cargo or rustc. GitHub Actions for upstream draft PRs #2658 and #2661 were created but are currently action_required with no jobs because the fork workflows await maintainer approval.

## Required repository gates

- `cargo fmt --all -- --check`
- `cargo metadata --locked --format-version 1`
- `cargo check --locked --all-targets --all-features`
- `cargo clippy --locked --all-targets --all-features -- -D warnings`
- relevant package/unit/integration tests
- `scripts/security_preflight.sh --strict`
- warning, panic, swallowed-error, unsafe and oversized-file ratchets
- GitHub CI against the exact PR head SHA

Do not treat `cargo build` alone as proof. Follow the repository instructions for isolated `JCODE_HOME`, `JCODE_TEST_SESSION=1`, and private test sockets. Never use real credentials in tests.

## Issue #2 — auth proxy

| Case | Type | Input / setup | Expected |
|---|---|---|---|
| SEC-01 | Happy | Valid grant for tenant A/provider A; GET credential A | Returns only credential A |
| SEC-02 | Negative | Grant A with header provider B on credential GET | 403; no vault B lookup; no secret returned |
| SEC-03 | Negative | Grant A with provider B on refresh route | 403 before refresh; no secret returned |
| SEC-04 | Negative | No grant / malformed grant / expired grant | 403; no upstream request |
| SEC-05 | Negative | Both Content-Length and Transfer-Encoding | 400/close; upstream receives nothing |
| SEC-06 | Negative | Invalid, negative, overflow or duplicate Content-Length | 400/close; upstream receives nothing |
| SEC-07 | Negative | Unsupported transfer encoding | 400/close; upstream receives nothing |
| SEC-08 | Negative | Body exceeds configured hard limit | 413/close; no allocation proportional to attacker size |
| SEC-09 | Regression | Valid zero-length and bounded body request | Existing valid request still proxies |
| SEC-10 | Isolation | Concurrent requests with two tenants and different provider canaries | No cross-tenant or cross-provider leak |
| SEC-11 | Resource gate | Missing/invalid grant with a declared non-empty Content-Length but no body bytes sent | Immediate 403 before body read/allocation; no upstream connection |

## Issue #1 — OpenAI usage exhaustion

| Case | Type | Input | Expected |
|---|---|---|---|
| QUOTA-01 | Boundary | 98.9%, no hard limit | Not locally exhausted |
| QUOTA-02 | Boundary | 99.0%, no hard limit | Not locally exhausted solely due rounding |
| QUOTA-03 | Boundary | 99.9%, no hard limit | Not locally exhausted solely due rounding |
| QUOTA-04 | Boundary | 100%, no authoritative hard-limit flag | Request policy must follow provider contract; do not infer beyond evidence |
| QUOTA-05 | Positive stop | hard_limit_reached=true | Exhausted |
| QUOTA-06 | Positive stop | explicit ordinary_usage_allowed=false | Exhausted |
| QUOTA-07 | Allowed | ordinary_usage_allowed=true, rounded window at 100% | Not blocked locally |
| QUOTA-08 | Unknown | Missing or stale window data | Unknown/recheck, not a fabricated hard stop |
| QUOTA-09 | Multi-window | One exhausted, one still available window | Apply the documented provider rule, not a single rounded percentage |
| QUOTA-10 | Concurrency | Two parallel requests on same OAuth account near quota boundary | No false global lockout; provider remains authoritative |

## Existing quality regressions

- Model catalog: a new future model absent from bundled fallback must remain discoverable from the live catalog.
- Catalog refresh: preserve last-good data when live API fails.
- Local inference: test endpoint failure and model-not-loaded messages without paid fallbacks.
- Provider errors: custom-only provider failures must not cite unconfigured Anthropic/OpenAI/Copilot accounts.
- TUI: all changed chrome at narrow and wide widths; verify display-cell truncation.
- Swarm: worker cancellation, join, conflict, usage aggregation, and no unapproved paid overage.
- Telemetry: opt-out blocks every ordinary category; full transcript and connected-account email remain separately opt-in.

## Execution record — 2026-12-07

| Work item | Source commit | Test status | CI state | Evidence |
|---|---|---|---|---|
| Auth proxy provider binding and HTTP framing | `7f6ed0e3b215f96c1183c1b631e4f60956ce20a8` | Added; not executed | Upstream PR #2658 is `action_required`; no jobs scheduled | https://github.com/1jehuang/jcode/pull/2658 |
| OpenAI quota exhaustion | `a949ca8c659b29a38e85466cf6552ecdf1c23b50` | Added; not executed | Upstream PR #2661 is `action_required`; no jobs scheduled | https://github.com/1jehuang/jcode/pull/2661 |

The source changes above were also copied, without the Replica docs, to clean one-commit PR branches based directly on the pinned upstream baseline. The contributor cannot approve these fork-originated workflows; a maintainer with write access must approve them. Do not record a test as passing until a real job result is available.

## Result record

Every test row must be updated with exact command, exit status, commit SHA and CI URL. No pass status is recorded before execution.
