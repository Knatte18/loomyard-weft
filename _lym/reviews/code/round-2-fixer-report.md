---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1, commit `707c4af58`: `internal/farmlisten/state.go` `State.DownReason` keeps the opening of the no-farm reason and appends the way forward for a farm whose server refused to start.
  Every test that reads the reason checks that opening, so none broke.
- F2, commit `d7e4ed573`:
  - `internal/farmserve/probe.go`: `SelfCheck` takes the caller end's token, and `SelfCheckToken` is exported as the farm end's token.
  - `cmd/lymfarm/main.go`: `probeCommand` takes the test-only flag `-test-self-check-mismatch`, which flips one byte of the caller token.
  - `internal/farmserve/probe_integration_linux_test.go`: `TestProbeSelfCheckThatFailsExitsFive` runs `lymfarm --probe` with the flag and wants exit 5 and the self-check line.
  - Red-check: with the flip changed to `^= 0x00`, `TestProbeSelfCheckThatFailsExitsFive` failed under `lym gate test --tier 1` with exit 0 and output `1`; the flip is restored and `git status` is clean.
- Gate repair: the doc comment of `SelfCheckToken` in `internal/farmserve/probe.go` ran to 120 characters; it is now two sentences on two lines.
- Gate: `TestStartProbes`, `TestProbeSelfCheckThatFailsExitsFive` and `TestDownReason` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, `internal/farmserve/doc.go:21` still reads "over a fixed test token", which holds for production use; not changed, since the sentence is true and no reader is misled.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
