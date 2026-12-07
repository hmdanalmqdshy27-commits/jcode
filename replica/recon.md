# Recon — JCode

Date: 2026-12-07
Repository: https://github.com/1jehuang/jcode
Baseline: `ac93e870127dbe67ce4583a62c7759156e264656`
Working target: personal MIT fork, not a clean-room clone.

## Scope and user

Scope is the existing JCode Rust coding-agent harness and its documented integrations. The separate `1jehuang/jcode-desktop` repository is recorded as a related surface but is not included in this code-change scope unless separately forked and authorized.

Primary users are developers who use model providers and local repositories, including users coordinating multiple coding agents and users who need transparent inference costs.

## Core loop

A user chooses a provider/model, gives JCode a repository task, the agent reasons and invokes bounded tools, writes or changes files, runs validation, and returns a reviewable result; optional worker swarms parallelize parts of the task.

## Repository and module map

The root Cargo workspace is a large Rust 2024 workspace (many separately bounded crates). Major areas observed:

| Area | Key crates/files | Responsibility |
|---|---|---|
| Application orchestration | `jcode-app-core`, `jcode-agent-runtime`, `src/main.rs` | Session/run coordination and app wiring |
| Shared domain/base | `jcode-base`, `jcode-core`, `jcode-protocol` | Provider/auth/config/session primitives |
| Providers | `jcode-provider-core`, `jcode-provider-metadata`, provider-specific runtime crates | Auth, model catalogs, request/response transports |
| CLI/TUI | `jcode-tui`, `jcode-tui-core`, `jcode-tui-render`, `jcode-tui-permissions` | Interactive terminal workflow |
| Tools/MCP | `jcode-tool-core`, `jcode-tool-types`, `jcode-codemode`, MCP modules | Shell/file/web/tool integrations |
| Storage/memory | `jcode-storage`, memory-related crates | Local sessions, persistence and memory |
| Swarm | `jcode-swarm-core`, app-core communication | Worker creation, messaging, conflict signalling |
| Remote/serverless | `jcode-serverless`, `jcode-harness-api-server`, gateway modules | Remote execution and credential proxying |
| Telemetry | `jcode-telemetry-core`, `telemetry-worker` | Usage and optional content telemetry |
| Desktop | separate `jcode-desktop` repo | Desktop application; outside this fork's current write scope |

This map is a high-level inventory, not a full crate dependency graph. The architecture docs and `Cargo.toml` remain the authority for exact module boundaries.

## Interface inventory

These are stable interface/screen IDs for testing and documentation, not a claim that each is a web route.

| ID | Surface | Purpose | Important states |
|---|---|---|---|
| S01 | First-run / setup | Configure environment and discover existing credentials | fresh, partial setup, import approval, error |
| S02 | Provider login | Authenticate a provider or configure API key/local endpoint | logged out, ready, expired, failed, local |
| S03 | Model picker | Choose provider/model/effort | cached catalog, refreshed catalog, unavailable, unknown price |
| S04 | Session composer | Submit and edit task prompts | empty, composing, queued, streaming |
| S05 | Transcript | Read reasoning, tool activity and results | streaming, tool pending, failure, resumed |
| S06 | Permission gate | Approve/deny risky tool operations | allow, deny, policy mode, unsupported capability |
| S07 | Tool detail/output | Inspect shell/file/web/MCP results | success, error, truncated, cancelled |
| S08 | Plan/todo | Track goals, work units and completion evidence | empty, active, blocked, done |
| S09 | Swarm/workers | Coordinate parallel agents | spawning, running, conflicted, waiting, failed |
| S10 | Session picker | Resume/search prior sessions | saved, server-side, orphaned, filtered |
| S11 | Usage/cost | Inspect tokens, rate equivalents, quotas and routing | live, stale, unknown, exhausted, reset available |
| S12 | Memory controls | Inspect local memory and optional extraction/retrieval | disabled, local results, remote inference, failure |
| S13 | MCP management | Configure/toggle servers and tools | connected, disabled, auth required, unavailable |
| S14 | Telemetry settings | Choose usage/content-sharing categories | enabled, opted out, content opted out, environment-forced |
| S15 | Self-development | Modify/build/reload JCode under controlled rules | preflight, building, test failure, reload |
| S16 | Remote/serverless surfaces | Use remote execution and tenant credential routing | online, missing grant, provider mismatch, retry |
| S17 | Desktop app | Separate desktop workflow | separate repository; not audited at screen-level here |

## User flows

- F01: first launch → setup disclosure → select provider → authenticate → first prompt.
- F02: change provider/model → refresh model list → select a supported route → verify auth.
- F03: prompt → inspect plan → approve tool calls → edit repo → run tests → final report.
- F04: coordinator spawns workers → workers edit disjoint files → conflict/status messaging → join → review.
- F05: provider throttles/exhausts → classify authoritative quota → offer approved alternate route/reset → retry without accidental spend.
- F06: inspect usage, API-rate equivalents and quota freshness → set cost/routing policy.
- F07: connect Ollama or LM Studio endpoint → discover available local models → run tool-enabled smoke test.
- F08: enable an MCP server → verify endpoint/auth → invoke a tool → disable/recover.
- F09: search/resume session → restore working directory and provider/model context.
- F10: inspect telemetry categories → opt out or explicitly opt in to content sharing.
- F11: enter self-development workflow → snapshot state → build and test isolated change → reload safely.

## Inferred entities

| Entity | Important fields / relationships | Evidence | Confidence |
|---|---|---|---|
| Provider route | provider ID, auth kind, endpoint, catalog strategy | provider metadata and OAUTH.md | High |
| Model | canonical ID, context/capabilities, source price, price freshness | model catalog/pricing modules | High |
| Credential/account | provider, credential source, account label, expiry/status | auth docs and credential-source docs | High |
| Session | ID, workspace, provider/model, lifecycle, transcript | session/storage docs | High |
| Turn | session, prompt/response metadata, usage, outcome | telemetry and session code | High |
| Tool invocation | tool name, args, permission, result/status | tool/protocol modules | High |
| Worker | parent session, task, branch/worktree, status, touched files | swarm architecture | Medium |
| Memory item | scope, content, source and optional embedding/relevance | memory architecture | High |
| MCP server | transport, endpoint, auth source, enabled tools | MCP docs/config | High |
| Tenant grant | tenant key, provider, expiry, signed scope | auth proxy source | High |
| Telemetry event | category, install ID, event ID, limited usage dimensions | TELEMETRY.md | High |

## Existing strengths to preserve

- Rust workspace with explicit crate boundaries.
- Many provider implementations and model-catalog paths.
- Local inference through Ollama and LM Studio.
- Session persistence/resume, native TUI, swarm coordination and memory.
- Explicit credential-source discovery and consent for importing external credentials.
- Cost/usage transparency and model-price lookup, including explicit unknowns.
- Broad CI quality and release gates.

## Initial risks / gaps

1. Auth-proxy credential retrieval/refresh appears to use a caller-provided provider header before enforcing the grant's signed provider.
2. HTTP/1 proxy parsing accepts malformed Content-Length as zero and can forward unsupported/conflicting framing.
3. OpenAI OAuth exhaustion heuristic treats >=99% reported usage as exhausted even without a provider-confirmed hard limit.
4. Error reporting for dead custom OpenAI-compatible profiles may blame unrelated built-in providers.
5. Ordinary anonymous usage telemetry is enabled unless the user opts out; full transcript sharing and OAuth-account email collection have separate opt-ins. The policy is documented, but discoverability and first-run consent merit review.
6. A large swarm can increase inference spend even when it uses little local RAM; concurrency and cost controls must be visible together.
7. Local inference is zero provider-token billing, not zero operating cost; hardware, memory, power, model quality and setup remain constraints.

## Out of scope for this phase

- A new web dashboard, SaaS, billing system, database, agent runtime or replacement architecture.
- Rewriting JCode's TUI/CLI to match a different product.
- Altering the separate Desktop repository.
- Bypassing vendor subscription/auth contracts to turn third-party subscriptions into free API access.
- Publishing a fork-branded commercial product or claiming official upstream affiliation.

## Size

Large (L/XL). The product is a mature multi-crate Rust workspace with provider, CLI/TUI, tools, swarm, storage, memory, serverless and a separate Desktop repository. Work must be a sequence of narrowly scoped, independently tested changes.
