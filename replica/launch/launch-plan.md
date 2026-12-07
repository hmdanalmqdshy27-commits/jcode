# Launch stage — upstream contribution readiness

This fork is not a separately marketed product. The relevant “launch” is a high-quality, maintainer-reviewable contribution to the upstream JCode repository.

## Release/contribution gates

1. A focused change maps to an existing upstream issue.
2. Scope is small enough to review and revert.
3. Tests reproduce the reported defect before the fix and pass after it.
4. CI is green for the exact PR head SHA.
5. No secrets, personal data, paid-service assumptions or unrelated formatting changes.
6. PR body contains: problem, root cause, implementation, test commands/results, risk, compatibility, and linked issue.
7. Request review only after evidence is complete.
8. Do not merge the upstream PR or publish release artifacts without separate authorization.

## Current sequence

- First: auth proxy security hardening (fork Issue #2; upstream reports #2631/#2633).
- Second: OpenAI quota exhaustion semantics (fork Issue #1; upstream #2657).
- Third: custom provider error attribution (upstream #2655).
- Fourth: local-provider onboarding and cost-aware swarms, if research proves value.

Status: no upstream PR has been opened.
