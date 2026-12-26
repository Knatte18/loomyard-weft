---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1: `foldCPU` in `internal/gateslot/baseline.go` stores a CPU count only with the time it was measured with.
  `TestPackageBaselines` has two new rows.
  Red-checked: with the old count logic restored, the test ran and failed on the row "a costlier measurement gives a kept CPU time no number of CPUs".
- F2: `confirmed` in `internal/gatecli/ratchet.go` sets `repeated` when it takes the CPU rise out as lone.
- F3: `confirmed` returns a loaded CPU rise as lone where it counts only beside a count's rise.
- F4: `Update-LinuxCpus` lifts an earlier run's hold on its first call with settings.
  The script's comment, `docs/gate-farm.md` and `lymnet/peerengine/doc.go` say so.
  The PowerShell was read only, since no Windows machine was at hand.
- F5: the four texts name the CPUs the farm gives with the lease.
  The gate passed with the changed template text, which settles the review's unverified point about a stored hash.
  In `docs/gate-farm.md` I also dropped "the farm's thread count" from the sentence on Go's default, which was stale on a held farm.
- F6: the feed's spawn list in `pattern/PATTERN-daemon-wakeups.md` names the two `wsl.exe` calls of the hold.
- F7: a failed CPU reading no longer replaces a good one in `runCommands`.
- F8: `lymnet/farmwire/doc.go` says a `RunResult` names the fewer of two readings.

F2, F3, F4 and F7 got no new test.

## Self-check

- fix-code-correctness: no findings. Its remark outside the lens, that the doc comment of `checkCosts` lacks the lone case F3 adds (LOW): fixed.
- fix-code-consistency, LOW: the doc comment of `farmTierRun` still named the farm's thread count: fixed.
- fix-proposal, LOW: F4's first call also replaces an `AllowedCPUs` limit set by hand on the farm user's slice: fixed with my own change.
  The proposal named no change.
  `docs/gate-farm.md` now says the limit is replaced; the call stays, since without it F4's hold is not lifted.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
