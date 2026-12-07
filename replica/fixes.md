# Evidence-backed fix and opportunity plan

| Rank | Problem/opportunity | Proposed response | Size | Discipline | Evidence | Decision |
|---|---|---|---|---|---|---|
| 1 | Caller-selected provider can reach vault credential retrieval/refresh before mismatch rejection | Bind lookup to verified grant provider; early reject mismatch; add canary regression tests | M | Backend, Build, Test, Diff | Fork source `auth_proxy.rs`; upstream #2633; PR #2658 | Patch committed; CI pending |
| 2 | Ambiguous/malformed HTTP framing crosses credential proxy boundary | Strictly parse request line/headers; reject CL/TE ambiguity, malformed/duplicate lengths and oversized bodies; do not forward unhandled hop-by-hop headers | M | Backend, Build, Test | Fork source `auth_proxy.rs`; upstream #2631; PR #2658 | Patch committed; CI pending |
| 3 | OpenAI usage marked exhausted at 99% without hard limit | Align logic with authoritative eligibility and hard-limit signals; test boundaries and concurrency | S/M | Build, Test, Diff | Fork source `usage/model.rs`; upstream #2657; PR #2661 | Patch committed; CI pending |
| 4 | Custom-provider failures blame unrelated providers | Improve error context and configured-provider attribution | S | Build, Test | upstream #2655 | Execute after security |
| 5 | Local models exist but zero-cost path can be hard to discover/configure | Improve local-provider onboarding/doctor, endpoint validation and quality warnings without new dependency | M | Recon, Design, Build | issue #4 resolved; catalog.rs has Ollama and LM Studio profiles | Test opportunity |
| 6 | Parallelism increases inference spend despite low local RAM cost | Couple swarm concurrency, provider budgets, model selection and usage estimates in the UX | M/L | Architect, Design, Build | docs/SWARM_ARCHITECTURE.md; one thin Reddit sample | Investigate |
| 7 | Ordinary telemetry is opt-out, while content-sharing/email are separate opt-ins | Audit first-run disclosure and consent model; propose changes with product-impact evidence before changing defaults | M | Entrepreneur, Design, Backend | TELEMETRY.md and is_enabled() source | Evaluate, no silent change |
| 8 | Sponsored discovery transparency/defaults | Verify current defaults and provenance; keep sponsored results clearly marked and make opt-out discoverable | S/M | Recon, Design, Build | changelog v0.37.0 and v0.65.0 | Verify first |

## Positioning hypothesis

Keep JCode's existing product identity. Improve the promise from “many agents at low RAM” toward “parallel coding workflows whose safety, cost and evidence remain understandable.” This is a product-quality hypothesis, not a marketing claim or a statistically validated market position.
