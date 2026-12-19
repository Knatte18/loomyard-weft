---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Blanking JobName would leave a Windows teardown unable to end an in-process loop: internal/pairteardown/loop_windows.go ends a loop only by terminating its named job, internal/proc/tied_windows.go killTreePlatform kills nothing, and runproc.End signals nothing on Windows. Windows keeps the detached keeper and loop instead (internal/loomcli/drivewiring.go sets InProcess only off Windows)."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed catcher alone reaches none of the goroutines runLoop starts, since they were plain go statements. The child watch's goroutine, which runs the loop's hooks, now starts through gopanic.Go so the catcher gets its panic."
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

- F1 (fixed differently): `internal/loomcli/drivewiring.go` runs the loop in the driver only off Windows.
  The `LoopSpec.InProcess` doc, the `loomcli` package doc and the change description say so.
  Read for the finding's unverified facts: a Windows step child is tied to the driver by its own kill-on-close job,
  but a teardown there would not end the driver's loop without the named job.
  The Windows gate has no test: no tier here runs on Windows.
- F2: the change description says why `loom checklist` and `creel hook-wait` are not folded.
- F3: the change description's Figures section says the `gatecli` and `boardcli` patterns stay built at load, and why.
- F4 (fixed differently): `runLoopInProcess` puts a `gopanic` catcher on the loop's context,
  which marks the loop log and panics again.
  `waitForChild` starts the child watch through `gopanic.Go`.
  The child wait and the signal watcher stay uncaught, and the change description says so.
  No test drives the catcher, since it ends the process.
- F5: a row in `TestUntilStop_EnvelopeCurrency` panics the in-process loop's exit hook.
  Red-checked: with the recover's mark removed, the row failed, its detail reading `not recorded` in place of the panic mark.
- F6: `writeStartHeapReportAndExit` unsets `LYM_START_HEAP_REPORT` after reading it.
  `TestWaitingProcesses_StartHeapStaysWithinBudget` ran and passed with it.
  No test covers the unset itself.
- F7: reworded the comments the finding names,
  plus `internal/shedrun/paths.go`, `internal/loomcore/landingreads.go` and `pattern/PATTERN-shed-driver.md`.
  The unmarked-exit stop detail now says `the loop and any keeper of it`, with its test strings updated.
- F8: the change description states what the start figures cover.

Gate runs used `--host local`: the farm refused this hub's build.

## Self-check

- fix-code-correctness, BLOCKING, catcher reaches no loop goroutine: fixed differently (child watch only; the other two goroutines run no loop hook besides the sender lookup).
- fix-code-correctness, MEDIUM, summary and doc claim uncaught goroutines are caught: fixed as proposed (summary narrowed; the doc already limits itself to the loop's context).
- fix-code-correctness, LOW, dangling `otherwise` in `loopLockOwner`: fixed as proposed.
- fix-code-consistency, MEDIUM, unmarked-exit text names a keeper an in-process loop lacks: fixed as proposed.
- fix-code-consistency, LOW, detached-loop wording in `shedrun` and `loomcore`: fixed as proposed.
- fix-code-consistency, LOW, same wording in `PATTERN-shed-driver.md`: fixed as proposed.
- fix-proposal, MEDIUM, summary bullet overclaims the catcher: fixed as proposed (same change as the correctness lens's).

## Disputed

## Deferred with reason

## Handed to the parent

## Rulings
