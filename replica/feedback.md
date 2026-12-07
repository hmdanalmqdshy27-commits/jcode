# Entrepreneur — public feedback synthesis

Date: 2026-12-07
Sample: 6 exact public Reddit comments across 2 threads. No star ratings.
Confidence: thin; not representative and not suitable for market-share or ranking claims.
GitHub Issues are analysed separately as technical evidence.

## What appears to work

- Parallel sessions, high process efficiency and low-RAM use are part of JCode's differentiator. One user reported: “thank you for jcode. using it efficiently on my low RAM laptop. keep developing” (Reddit, Jul 21 2026; source in reviews.csv).
- An early Reddit thread describes high customization, built-in memory, swarm and fast session spawning; it is developer-authored and must not be treated as independent validation.
- Local inference has been implemented since the original request in GitHub Issue #4. The maintainer reported successful Ollama authentication and a real local smoke prompt in April 2026. Do not spend work rebuilding this capability.

## Thin themes from public comments

| Theme | Evidence | Confidence | Implication |
|---|---|---|---|
| Cost of model inference | One user liked JCode but struggled to justify cost versus another agent | Thin: one comment | Free-first local route and cost controls should be easy to discover; never claim provider compute is free |
| Agent/session overload | One commenter asked how to follow many screens; another questioned sustainability of very high session counts | Thin: two comments, different threads | Make worker state, attention and aggregate spend legible; parallelism is not a goal by itself |
| Permission friction | One user asked why every action stopped | Thin: one comment | Audit policy modes and explain the specific permission reason; do not weaken safety gates |
| Low-RAM performance | One positive comment | Thin: one comment | Preserve low-memory behavior and include performance regression tests |
| Telemetry trust | One user objected to telemetry being on by default | Thin: one comment | Review first-run disclosure and consent UX; privacy improvements may trade off aggregate metrics |

## Separate GitHub issue evidence (not counted as reviews)

- #4 (Feb–May 2026): local model request; already resolved by Ollama and generic compatible endpoint support.
- #2657 (Dec 7 2026): 99% OAuth quota may be treated as exhausted without a hard limit.
- #2655 (Dec 7 2026): custom endpoint failure produces misleading provider attribution.
- #2633 (Dec 6 2026): credential retrieval/refresh may honour a caller-controlled provider selector instead of the provider in the grant.
- #2631 (Dec 6 2026): HTTP framing mismatch risk in the serverless credential proxy.

These reports indicate concrete engineering work, not statistically validated user-preference rankings.

## Decision

Do not position this fork as a replacement product. Prioritize reliability/security first, then make existing no-inference-cost paths (Ollama/LM Studio) more discoverable and cost controls more understandable. Re-evaluate after a broader, human-collected sample from at least three independent user-feedback sources.
