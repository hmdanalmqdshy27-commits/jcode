# Architecture decision map — improve JCode in place

Baseline: `ac93e870127dbe67ce4583a62c7759156e264656`
Date: 2026-12-07

## Architecture rule

Preserve the current Rust workspace and its crate boundaries. No new web frontend, database, hosted agent runtime, billing provider or paid dependency is justified by the current evidence. Each change belongs in the existing crate that owns the behavior.

## Logical path

```
CLI entry / config
    -> app-core session and turn orchestration
        -> provider-core + provider-metadata
            -> provider-specific runtime / transport
        -> tool-core + protocol + permission policy
            -> filesystem / shell / web / MCP tools
        -> swarm / memory / todo coordination
    -> storage and local session state
    -> TUI rendering and interaction

Separate, optional operational surfaces:
    serverless gateway + tenant auth proxy
    telemetry worker
    Desktop app in a separate repository
```

This is a responsibility map, not a substitute for a full Cargo dependency graph.

## Decisions

| Decision | Choice | Reason |
|---|---|---|
| Runtime | Keep Rust and Tokio | Existing performance and concurrency model |
| Provider abstraction | Extend existing provider-core/metadata/runtimes | Avoid duplicate provider stacks |
| Local inference | Reuse Ollama, LM Studio and generic OpenAI-compatible transports | Already present, no hosted inference bill |
| Price metadata | Reuse existing resolver and models.dev catalog; preserve unknown state | Free catalog metadata is not inference, and stale/unknown price must not look free |
| Session persistence | Keep current storage/session architecture | No evidence it needs replacement |
| Security fixes | Put auth-proxy logic in jcode-serverless; quota logic in jcode-base usage module | Correct ownership and existing test placement |
| UI | Change existing TUI/CLI components only when supported by measured workflow evidence | No separate dashboard requested |
| Cloud | Make self-host/bring-your-own endpoint the default alternative to optional hosted services | No new recurring infrastructure cost |

## Schema/API impact

The initial fixes require no database migration and no new public API surface.

- Issue #1 changes only usage-exhaustion semantics and tests.
- Issue #2 changes HTTP parser/credential routing and tests.
- Free-first local inference improvements should reuse existing provider config and login flows unless recon proves a missing capability.

## Risk and failure modes

- Credential/tenant confusion: grant provider and tenant key must remain the authority.
- HTTP request smuggling: both sides must agree on exact message framing; reject ambiguous requests.
- Quota misclassification: local heuristics must not override explicit provider allowance/hard-limit state.
- Model catalog drift: preserve last known-good catalog, mark freshness, never invent a free price.
- Local context mismatch: use the model's serving context, not just trained context.
- Swarm cost explosion: per-worker usage and aggregate budget must be visible.
- Offline/weak network: fail clearly and avoid unnecessary repeated metadata fetches.
- Cross-platform regression: run targeted tests on supported OS matrix in CI.

## Implementation order

1. Security proxy regression tests and fix (Issue #2).
2. OpenAI quota boundary tests and fix (Issue #1).
3. Custom provider error attribution (upstream #2655).
4. Local model setup/health UX, after verifying current CLI doctor and auth-test surfaces.
5. Cost-aware swarm and low-bandwidth improvements, only after establishing a baseline metric.
6. Telemetry/sponsored-discovery consent UX, following an explicit product decision.

## What we will not do

No replacement runtime, no extra payment system, no provider OAuth impersonation, no automatic increase to paid overage, no hidden service dependency, and no mass rewrite of existing crates.
