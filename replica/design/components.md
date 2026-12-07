# Design audit — CLI/TUI, not web screens

Status: initial inventory only; no design tokens or component styling changed.

## Design principles

- Preserve JCode's terminal-first interaction model and existing visual identity.
- UI chrome must fit the available terminal-cell width; use display-cell calculations, not Unicode character counts.
- Reuse current limit-bar, status, progress, error and modal renderers rather than invent parallel patterns.
- Improve legibility of model/provider, quota freshness, spend estimate, worker ownership and permission reason.
- Do not render cost as a charge when it is only an API-rate equivalent.
- Distinguish local inference, API-key billing, subscription route and hosted inference in labels.
- Preserve keyboard-first interaction, narrow terminal support and screen-reader-friendly semantics where possible.

## Component inventory to inspect before edits

| Component | Key states | Design question |
|---|---|---|
| Provider/model picker | available, logged-out, unavailable, stale catalog | Can a user distinguish local, free-tier, API-key and subscription routes? |
| Usage/info widget | live, stale, unknown, exhausted | Are hard limits separated from rounded estimates? |
| Turn footer/status line | streaming, completed, rate/usage unknown | Can price-equivalent text fit narrow terminals without hiding important status? |
| Permission prompt | allow, deny, policy, unavailable | Does the UI explain why a tool is blocked? |
| Worker/swarm gallery | queued, running, waiting, conflicted, failed | Can users understand status and combined spend at a glance? |
| Session picker | saved, orphaned, server, search | Can users locate sessions without scanning huge lists? |
| Telemetry settings | usage, content, connected account categories | Is the consent distinction clear and persistent? |
| MCP controls | enabled, disabled, failed | Is the server state visible before tool use? |
| Error surface | provider, network, quota, credential, tool | Does the message identify the actual failing route and recovery action? |

## Token and visual-diff status

No screenshots or reference captures have been collected for the actual TUI states in this phase. Therefore the Replica web-oriented color contrast/token helper and screenshot pixel-diff helper are not applicable yet. Before changing colors, capture terminal state snapshots at narrow/wide widths and inspect current theme roles. No WCAG pass or visual-parity score is claimed.
