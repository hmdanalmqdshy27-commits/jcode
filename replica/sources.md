# Evidence sources

Pinned source review date: 2026-12-07
Source repository baseline: `ac93e870127dbe67ce4583a62c7759156e264656`
Replica source pin: `Jakeschincariol/replica-skill@77c9436`

## Primary product and technical sources

| Source | URL | What it supports |
|---|---|---|
| JCode source repository | https://github.com/1jehuang/jcode | Product, code, issues, releases |
| README at reviewed baseline | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/README.md | CLI/TUI, provider support, swarm and self-development claims |
| MIT licence | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/LICENSE | Modification and redistribution terms with copyright notice |
| Repository contribution rules | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/CONTRIBUTING.md | PRs must link an existing issue and include evidence |
| Repository agent instructions | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/AGENTS.md | Rust/TUI rules, tests and safe development workflow |
| OAuth/authentication guide | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/OAUTH.md | Provider-specific subscription/API-key routes and credential paths |
| Credential source map | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/docs/AUTH_CREDENTIAL_SOURCES.md | Canonical auth status and consent-gated import sources |
| Telemetry policy | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/TELEMETRY.md | Collection categories and opt-in/opt-out behavior |
| Local model/provider catalog | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/crates/jcode-provider-metadata/src/catalog.rs | Ollama/LM Studio routes and provider metadata |
| Model pricing resolver | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/crates/jcode-base/src/model_pricing.rs | Free public price metadata and unknown-price behavior |
| Serverless auth proxy | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/crates/jcode-serverless/src/auth_proxy.rs | Tenant grants, credential vault and HTTP boundary |
| OpenAI usage model | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/crates/jcode-base/src/usage/model.rs | Usage-window exhaustion calculation |
| Dependency security triage | https://github.com/1jehuang/jcode/blob/ac93e870127dbe67ce4583a62c7759156e264656/docs/SECURITY_DEPENDENCIES.md | Current known dependency advisory triage |

## Pricing and local operation

- Official pricing: https://jcode.sh/pricing
- Official product site: https://jcode.sh/
- Official Ollama: https://ollama.com/
- Official LM Studio: https://lmstudio.ai/
- Ollama OpenAI-compatible API docs: https://docs.ollama.com/api/openai-compatibility
- LM Studio API docs: https://lmstudio.ai/docs/app/api/endpoints/openai

JCode software is MIT/open-source with no feature gates. The published paid hosted-inference subscription is a separate inference/compute service; it is not evidence of a paid feature gate in the application. Model inference, cloud compute, network egress and commercial API access still have real costs.

## Public user feedback and issue reports

| Source | URL | Type | Use / limitation |
|---|---|---|---|
| Local-model request #4 | https://github.com/1jehuang/jcode/issues/4 | GitHub feature request, Feb–May 2026 | Request for Ollama/local models; maintainers later reported it was implemented and tested. Do not re-add the same feature. |
| OpenAI quota issue #2657 | https://github.com/1jehuang/jcode/issues/2657 | GitHub bug report, Dec 7 2026 | Request blocked at 99% with no hard limit; relevant reliability signal, not a market review. |
| Provider error attribution #2655 | https://github.com/1jehuang/jcode/issues/2655 | GitHub bug report, Dec 7 2026 | Custom provider failure is described as unrelated Anthropic/OpenAI/Copilot exhaustion. |
| Auth proxy issue #2633 | https://github.com/1jehuang/jcode/issues/2633 | GitHub security report, Dec 6 2026 | Caller-supplied provider header may select another vault secret. |
| HTTP framing issue #2631 | https://github.com/1jehuang/jcode/issues/2631 | GitHub security report, Dec 6 2026 | Content-Length / Transfer-Encoding handling may desynchronize proxy and upstream. |
| User experience thread | https://www.reddit.com/r/PiCodingAgent/comments/1ud9vrh/i_made_my_own_coding_agent_harness/ | Reddit discussion, Jun 23–Sep 1 2026 | Small public comment sample: cost, managing many sessions, low-RAM usefulness, permission friction and telemetry concern. |
| Early product discussion | https://www.reddit.com/r/ClaudeAI/comments/1r8z1dx/jcode_a_better_coding_agent_tui_harness_for/ | Reddit discussion, Feb 19–Jul 31 2026 | Early reactions to OAuth, harness behavior and contribution openness; developer-authored announcement, so treat as biased. |
| Parallelism discussion | https://www.reddit.com/r/opencodeCLI/comments/1s75tko/why_do_you_guys_use_opencode/ | Reddit discussion, Mar 29 2026 | A commenter questions whether many simultaneous agent sessions are sustainable; single opinion, not consensus. |

## Research limitations

- No App Store/Google Play rating corpus applies to this terminal-first product.
- Current user-review sample is far below Replica's 100+ target and comes from only a small number of Reddit discussions. GitHub Issues are tracked separately as technical reports, not counted as reviews.
- Community posts may be self-promotional, translated, or unrepresentative; they guide hypotheses only.
- Pricing and provider free tiers can change. Recheck official terms, account eligibility and prices immediately before implementing a recommendation.
