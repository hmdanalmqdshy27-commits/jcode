# Build log

## 2026-12-07 — initial working baseline

- Verified public upstream `1jehuang/jcode`.
- Created personal fork `hmdanalmqdshy27-commits/jcode`.
- Verified fork permissions and source relationship.
- Created isolated branch `work/replica-jcode-evolution-2026-12-07` from `ac93e870127dbe67ce4583a62c7759156e264656`.
- Enabled Issues on the personal fork.
- Created fork tracking Issues #1 and #2 for quota and auth-proxy work.
- Read Replica source skills pinned at `Jakeschincariol/replica-skill@77c9436`.
- Inspected the current source paths for the two first candidate fixes.
- No code change or test execution has yet occurred.

## 2026-12-07 — two scoped source patches and upstream draft PRs

- Committed the Replica work programme in `ca2a8b1a20ea66f9856109361f14d30d106de736`.
- Created fork Issues #1 (quota) and #2 (auth proxy).
- Implemented auth proxy provider-family binding, strict HTTP/1 framing validation, bounded request reads, hop-by-hop header stripping and canary regression tests in `7f6ed0e3b215f96c1183c1b631e4f60956ce20a8`.
- Independent review found a follow-on resource-exhaustion risk: unauthenticated request bodies were read before grant verification. Fixed this in `a3373db7340116967b440b305d9816b664392442` by verifying grants before body reads/allocations (the existing local summary route remains unchanged) and adding a socket-level regression test.
- Opened clean upstream draft PR #2658 from `fix/auth-proxy-grant-framing-2026-12-07`; the branch contains only `auth_proxy.rs`.
- Implemented authoritative quota exhaustion semantics and 98.9/99/99.9/100% boundary tests in `a949ca8c659b29a38e85466cf6552ecdf1c23b50`.
- Opened clean upstream draft PR #2661 from `fix/openai-quota-authorization-2026-12-07`; the branch contains only the three usage implementation/test files.
- Linked fork Issues #1/#2 to the upstream draft PRs.
- GitHub Actions created runs for both PRs, but every run returned `action_required` with no jobs. This is a maintainer approval gate for fork-originated workflows, not a test result.
- Confirmed the execution container has no `cargo` or `rustc`; no Rust formatting, compilation, unit tests, clippy or security preflight has been run. No test is recorded as passed.

## Next

1. Obtain maintainer approval for workflows on PRs #2658 and #2661.
2. Run the focused serverless and usage tests plus repository quality gates; repair any real failures.
3. Review the resulting diffs independently and keep both PRs in draft until CI and code review are clean.
4. Continue with upstream #2655 provider error attribution and the free-first/local-inference audit.

