# Diff and implementation baseline

Date: 2026-12-07
Fork branch: `work/replica-jcode-evolution-2026-12-07`
Source baseline: `ac93e870127dbe67ce4583a62c7759156e264656`

## How parity is interpreted

JCode is an existing software fork, not a clean-room replica of another app. The standard Replica parity helper is therefore not used to measure “feature parity with upstream”: a score of 100 would merely mean no changes were made, not that the user's improvement objectives were met.

Use `features.csv` as a scoped engineering status map:
- `present`: capability exists in upstream baseline and should be preserved.
- `partial`: capability exists but the acceptance criteria or UX need additional proof.
- `reported defect`: an issue is publicly reported and source evidence supports investigation.
- `missing`: enhancement does not exist as a dedicated behavior yet.
- `skip`: deliberately excluded with a reason.

## Initial branch delta

- New application code: 0 files.
- New test code: 0 files.
- New Replica programme files: pending first documentation commit.
- Upstream source SHA at baseline: `ac93e870127dbe67ce4583a62c7759156e264656`.
- Fork master initially pointed to the same SHA.
- Working branch was created from that SHA.
- No source files in upstream were modified.

## Acceptance score

Not yet meaningful. The improvement programme has not produced a source diff. Do not use a percentage until there are implemented features, their acceptance criteria and test evidence.
