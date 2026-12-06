---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The finding asks for a rewrite of the non-farm integration tests (scopes_integration_test.go, test_integration_test.go, detachfront_integration_test.go) into I/O-free code with tier0 rows, plus a re-measure of two runs per tier on the final commit. That is a task of its own, and no review or change description names which decisions of those files can move without I/O. Deferred in two rounds in a row. The parent chooses: open that rewrite, or accept the figures reached (75.6 s at tier1, 67.0 s at tier2) against the Goal's 20 s and 30 s targets. Either way, a decision recorded with lym loom decision add closes it; the two-runs-per-tier re-measure on the final commit stays open until the parent chooses."
  - id: F2
    disposition: fixed
---

## Changes

- F2, `internal/gatecli/farm_integration_linux_test.go` (commits `f16149a6d`, `08599723a`):
  - `TestFarmListenAuthenticatesTheFarm` again writes a truncated token (`"11"`) and a non-hex token (`strings.Repeat("zz", 32)`) to the token path with mode `0o600`, and asserts `requireRefusal` names "holds no farm token; way forward: remove that file" for each, before it writes the valid token.
  - The test's doc comment names the two refusals.
  - `_lym/landing/summary.md` now says the test keeps the truncated-token and non-hex-token refusals. `lym loom validate-description` reports ok.
  - Red-check: `TestFarmListenAuthenticatesTheFarm`, tier1. I swapped `TokenUnreadable` and `TokenInvalid` in `runFarmListen`'s `errors.As` switch in `internal/gatecli/farm.go`. The test failed on both new refusal assertions, the gate showing 1 failed. I restored the switch, and `git diff` was empty.
  - The restored test passes on the gate at tier1.

## Self-check

- fix-code-correctness: returned a report, no findings.
- fix-consistency: LOW, the test's doc comment omitted the two restored refusals. Fixed as proposed in `08599723a`.
- fix-proposal: returned a report, no findings.
- fix-affected-set: returned a report, no findings. It left F1 unchecked, which is deferred.

## Disputed

None.

## Deferred

F1, as in the frontmatter. It needs the parent's choice between the rewrite and accepting the measured figures.

## Rulings

None.
