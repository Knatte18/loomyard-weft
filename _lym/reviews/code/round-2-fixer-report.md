---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1 (carried F11), under the parent's ruling of option (b), mail #4411:
  - `LimitCoreDumps` in `internal/farmserve/sandbox_linux.go` takes `keepLowerHardLimit`.
    The EPERM fallback to a core limit of 0 runs only when it is set; otherwise the Setrlimit error is returned.
  - `RunInit` passes `opts.StandIns`, which the server sets exactly for the non-root mode.
    `cmd/lymfarm/main.go` passes `opts.NonRoot`, with the call moved below the test-root block that sets it.
    The `!linux` stub takes the same argument.
  - `startRunner` in `runner_integration_linux_test.go` passes the new `NonRootRunnerFlag` from `export_linux_test.go`,
    so the directly started runner is in the non-root mode as the server's runners are.
  - `doc.go`, the `StandIns` doc in `launch.go` and the design bullet in `_lym/landing/summary.md` say the fallback is test-only.
    `lym loom validate-description` passes.
  - Gate: `lym gate test --tier 1 ./internal/farmserve ./cmd/lymfarm` passed 79 with 2 skips, the core-limit subtests that skip under the gate's hard limit of 0.
  - No red-check: the change adds no test and no assertion.
    No test pins `LimitCoreDumps(false)` returning the EPERM error, since a root server cannot reach it and the gate holds no non-root server run without the mode.
- F2: `doc.go` now says no test issues a call of another audit architecture, such as i386's `int 0x80`, and that an x32 probe row runs on amd64.

- Gate repair: the gate refused three comments that wrapped mid-sentence, in `doc.go` (two places) and `sandbox_linux.go`.
  Each now holds one sentence per line, with no change in meaning.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW: `StandIns` now decides the core-limit fallback but its doc did not say so. Fixed as proposed, in `launch.go`.
- fix-proposal, LOW: `doc.go`'s "a server not run as root serves without a root" omitted the core-limit exit. Fixed as proposed, in `doc.go`.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
