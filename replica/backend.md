# Backend and provider boundary review

## Existing backend model

JCode has a local-first CLI/TUI runtime and provider-specific remote transports. Credentials are stored in local JCode files or approved external credential stores. The serverless layer is an optional remote execution/credential-routing surface, not a requirement for the normal local agent loop.

## Free-first requirements

1. Prefer local Ollama or LM Studio for inference with no per-token provider bill.
2. Support user-owned OpenAI-compatible endpoints through existing profiles.
3. Preserve bring-your-own-key routes with provider billing clearly attributed to the provider, not JCode.
4. Treat free tiers as provider-specific, rate-limited and changeable. Do not hard-code a free status without timestamped official evidence.
5. Distinguish model downloads, local compute, hosted inference, API charges and JCode software licence costs.
6. New infrastructure must be optional and self-hostable; no paid dependency may become required for core CLI operation.

## Security observations requiring tests

- `crates/jcode-serverless/src/auth_proxy.rs`: signed grant returns tenant/provider scope, but vault credential GET/refresh path currently derives the lookup provider from an incoming header before later generic-route mismatch validation. Fix Issue #2.
- The same file parses invalid Content-Length as zero and can retain framing headers not implemented by its parser. Strictly reject ambiguous framing, malformed/duplicate lengths and oversized bodies before forwarding. Fix Issue #2.
- `crates/jcode-base/src/usage/model.rs`: the OpenAI `exhausted()` method uses a rounded 99% window threshold even if no hard limit was reported. Align it with provider-authoritative state. Fix Issue #1.
- Existing external-auth import is consent-gated. Keep the source file read-only and never broaden credential discovery silently.
- Do not use unsupported OAuth client contracts to make paid subscriptions appear to be free API access.

## Telemetry/privacy review

`TELEMETRY.md` distinguishes ordinary usage events from full transcripts and OAuth-account email collection. Full transcripts and connected-account emails have separate explicit opt-ins; ordinary anonymous usage telemetry is enabled unless the user opts out via settings, marker file or environment variables. First-run disclosure and default semantics should be evaluated together; no collection-category expansion is permitted in this project.

## Dependencies

No new dependency is proposed. Use existing Tokio, HTTP, serialization and test facilities. Before changing any dependency, identify the exact functionality gap and check the existing `SECURITY_DEPENDENCIES.md` triage.
