---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds. Instead of changing RunMemoryCapped's signature, which its tests use as a two-result function, a new proc.RunMemoryCappedVia returns treeKilled and takes a start, which F4 also needs; RunMemoryCapped and testcover's runner are unchanged. Everything else is as proposed."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed two-case statement is false on Windows, where the cap is a job object's memory limit (RunMemoryCapped's doc comment), so the data-segment case is narrowed to a Linux host that cannot cap a scope and Windows is named beside it."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The named test was run with the finding's own call and passed, so the change description records it as run, not as unrun."
  - id: F7
    disposition: fixed
---

## Changes

Commits `65b608390` and `89d09b8c0`; `_lym/landing/summary.md` is edited and validates.

- **F1.**
  `runPackageTimings` fails on a `go test` ended by a signal (exit code -1).
  `proc.RunMemoryCappedVia` returns `treeKilled`, which `runRedundancyCapped` logs and reports as a cap kill.
  The `RunMemoryCapped` allowlist text in `cmd/lym` and the `proc` package doc name the new function.
- **F1 test.**
  `TestRunMemoryCapped_AKillOfAChildLeavesTheCommandRunningAndEndsItsScope` now runs `RunMemoryCappedVia` and asserts `treeKilled`.
  Red-checked in tier1 with `treeKilled` forced to false: it failed with `killed false, tree killed false, <nil>`.
  The farm host skipped it for lack of a scope, and the gate ran it on this machine.
- **F1 untested.**
  The signal-exit refusal in `runPackageTimings` and the outer process's `treeKilled` branch have no test.
- **F3.**
  Package doc, `redundancyRunMemory` and `runRedundancyCapped` comments, and the change description state each host's cap.
- **F4.**
  The outer process forwards SIGINT, SIGTERM and SIGHUP, skipping any that is ignored.
  On Linux, `cmd/testtiming/tie_linux.go` sets `Pdeathsig` SIGKILL and locks the thread for the whole run.
  Not verified by any test: the forwarding, and that `Pdeathsig` survives `systemd-run`'s exec chain.
  Only the capped process is signalled; the go commands it started are not.
- **F5.**
  The Check by hand step states what the figure measures.
- **F6.**
  The change description has a `Tests run` section.
- **F7.**
  The exit message renders `ProcessState`.

Gate: `lym gate test --guards` passed over `./cmd/testtiming ./internal/proc ./cmd/lym`, and over `./cmd/testtiming` for the second commit.

## Self-check

- fix-code-consistency, LOW (`redundancyRunMemory` comment still claims a tree cap): fixed as proposed.
- fix-code-consistency, LOW (Design decisions bullet claims a per-test scope on every host): fixed as proposed.
- fix-code-consistency, LOW (`Blast radius` omits `proc`): disputed, every fix worse. `lym loom validate-description` refuses `testtiming, proc` ("want one word"), and `testtiming` names what breaks, since `RunMemoryCapped`'s behaviour is unchanged.
- fix-code-correctness: no findings.
- fix-proposal, LOW (F3 wording false on Windows): fixed as proposed.

## Disputed

None among the review's findings.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
