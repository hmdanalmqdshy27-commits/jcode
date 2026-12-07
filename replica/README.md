# JCode evolution — Replica work programme

Date: 2026-12-07
Target: `1jehuang/jcode`
Working fork: `hmdanalmqdshy27-commits/jcode`
Working branch: `work/replica-jcode-evolution-2026-12-07`
Upstream baseline: `ac93e870127dbe67ce4583a62c7759156e264656`
Replica source: `Jakeschincariol/replica-skill@77c9436`
Status: evidence-backed audit; two scoped source patches are committed in the fork and represented by separate upstream draft PRs; tests await maintainer-approved CI.

## Mission

Improve JCode itself using all eleven Replica disciplines. Preserve the upstream product, architecture, identity, working capabilities and MIT attribution. Reuse before replacing. Build only verified gaps. The target is a safer, more capable and more cost-efficient JCode—not a new product, a web dashboard, or a rewrite.

## Non-negotiable constraints

1. Work only in this fork and on an isolated feature branch. Never push to or modify upstream `master`.
2. Do not remove paid inference billing by bypassing providers, subscriptions, OAuth eligibility, quotas, terms, or paywalls.
3. Make zero-cost operation practical where legitimate: local inference, compatible endpoints, free/open tooling, self-hosting where technically viable, reduced token use, and cost transparency.
4. No new paid runtime dependency, cloud service, API account, secret, credit-card commitment or production deployment without a strong case and explicit permission.
5. Existing code is the baseline. Do not replace working architecture merely to make the implementation look new.
6. Every code change needs a linked issue, focused regression tests, reviewable diff, exact commit SHA and CI evidence.
7. An upstream PR may be prepared after validation; merging, publishing a release or deploying production remains outside this work programme unless separately authorized.

## Replica stages and adapted deliverables

| Stage | JCode-specific application | Current state |
|---|---|---|
| Recon | Workspace, CLI/TUI/Desktop surfaces, flows, provider paths, public docs, open issues and risk inventory | Initial evidence collected; deeper coverage remains |
| Entrepreneur | Public user feedback, GitHub requests, cost and usability gaps; no fabricated review counts | Small, explicitly thin sample |
| Architect | Preserve Rust crate boundaries; choose narrow vertical slices and record trade-offs | Initial architecture map and vertical-slice decisions |
| Design | CLI/TUI states, themes, keyboard flow, terminal-cell layout, accessibility | Inventory started; no palette changes |
| Build | Scoped source changes in existing crates, issue-linked commits | Two patches committed in fork; separate draft PRs opened |
| Backend | Provider auth, credential vault, local inference and HTTP boundaries | Auth-proxy scope patch committed; security tests added |
| Test | Rust unit/integration tests, CI gates, security regressions | Regression tests added; not run; CI runs are held for maintainer approval |
| Diff | Compare planned outcomes with actual branch changes and evidence | Two isolated one-commit PR branches; no source tests proven yet |
| Brand | Preserve JCode name and identity; MIT and third-party notice audit | Policy set; detailed audit pending |
| Launch | Contribution-quality PR and release notes, not a separate product launch | Two upstream draft PRs, awaiting CI approval |
| Deploy | Preflight only; no live deploy, release publication or infra mutation | Blocked/not applicable without explicit release scope |

## First scoped work items

- [Issue #1](https://github.com/hmdanalmqdshy27-commits/jcode/issues/1): correct OpenAI OAuth exhaustion at a rounded 99% when no authoritative hard limit is reported.
- [Issue #2](https://github.com/hmdanalmqdshy27-commits/jcode/issues/2): bind auth-proxy credential retrieval/refresh to the signed provider and reject ambiguous HTTP request framing.

Two scoped patches have since been committed to the working fork and submitted as separate upstream draft PRs. The regression tests are present in source but remain unexecuted pending maintainer approval of GitHub Actions; neither issue is marked fixed.

## What “free” means here

The JCode application itself is published as MIT/open source with no feature gates. The paid hosted-inference offer is a separate compute service. Inference costs are real costs incurred by a model provider or host; this programme will not disguise or circumvent them.

Priority order:
- First: built-in local routes already present (Ollama and LM Studio).
- Second: user-owned compatible endpoints and legitimately free provider tiers, with their limits and terms stated.
- Third: model/token routing, context compaction, caching, concurrency controls and budgets that reduce real inference spend.
- Fourth: optional self-hosting for users who own the required hardware and operations capacity.

A “free” price must be source-backed, time-stamped, scoped to the account/model/region and revalidated. Unknown pricing must stay unknown, never be reported as zero.

## Evidence and measurement discipline

- GitHub/source facts are pinned to the baseline SHA above unless a later SHA is explicitly stated.
- A reported issue is not labelled a reproduced vulnerability until a focused test demonstrates it.
- Public comments are not representative market research. The first feedback sample is one Reddit discussion plus GitHub issue reports; themes are marked thin.
- No percentages of completion are assigned to unimplemented stages.

## Immediate next step

Obtain maintainer approval for the fork-originated workflow runs on [PR #2658](https://github.com/1jehuang/jcode/pull/2658) and [PR #2661](https://github.com/1jehuang/jcode/pull/2661), then resolve any CI feedback before moving either PR out of draft. Continue the free-first/local-inference audit and the next evidence-backed issue (#2655 provider error attribution) without adding a paid dependency.
