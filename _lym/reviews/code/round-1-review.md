---
verdict: APPROVED
---

The review range is `git diff 700ce25f2..HEAD`: one commit, e5cf2b93a, changing only `internal/areacli/area_test.go`.
It is judged against the board entry under `## Goal` of `_lym/discussion/decision-record.md`, amended by the parent's `No test seam` entry.
No lens and no handler check raised a finding.

## Focus answers

- **The wait loop's bound.**
  The pane's `while [ ! -e .left ]` loop has no bound of its own.
  `pane` waits for the pane's status file through `eventually` with `areaWait` of 90 s (`internal/areacli/area_test.go:44`, `:159`, `:236`).
  When the setsid script never marks, the subtest fails with `waited 1m30s for the pane command setsid sh '…/detachedN.sh' …`, a clear failure naming the helper's script, never a hang until the package timeout.
  Not a defect.
- **The mark follows `setsid`.**
  The `&` binds to `setsid sh '<stem>.sh' > /dev/null 2>&1` alone, so the loop runs in the pane's foreground.
  The background job of a non-interactive shell stays in the pane shell's process group without leading it, so `setsid(1)` calls `setsid()` and execs `sh` with no fork.
  Should it fork, its child still calls `setsid()` before the exec.
  `touch` is the script's first line, so the mark exists only once the script has left the pane's session.
  Not a defect.
- **The call sites.**
  The two dobby starts (`:948`, `:1017`), the reboot script (`:970`), the detached fill (`:1101`) and the survivor (`:1370`) each keep their command and quoting.
  The `/dev/null` redirect on the setsid shell is inherited through `exec`.
  `exec` keeps the dobby's pid and its command line `lym beam dobby <prime>`, which `one` matches; the wrapper's and the pane's command lines hold no `beam dobby`.
  No call site reads the pane's output or exit code.
  Not a defect.
- **The `detached` counter and the probe directory.**
  Each rig counts from zero under its own hub: `rig` under `rig.hub.Path`, `second` under `rig.other.hub.Path`, so no two stems meet.
  The numbered `detachedN` stems also stay apart from `detachInto`'s unnumbered `detached` stem at `:1275`.
  `writeFile` creates the parent directory (`internal/areacli/cli_test.go:144`), so `probe/` exists for every caller.
  Not a defect.
- **The root cause across the package.**
  The `Root-Cause:` trailer names the defect the diff removes: the pane's session leader exiting while its `setsid ... &` child may still sit in the pane's foreground process group.
  Every `setsid ... &` pane start in `area_test.go` now goes through `detachFromPane`.
  The one `setsid` left in the package, `setsid sleep 617 &` inside `detachInto`'s body at `:1276`, runs in a detach-client script that lives until the test releases it, and the subtest asserts that the sleeper ends with the attach, so an early hangup there cannot fail it.
  `startDetached` detaches through `proc.Detach` from Go, with no pane.
  No other file of the package starts a process with `setsid`.
  Not a defect.

## Rejected

- The remaining `setsid sleep 617 &` in `detachInto` (`internal/areacli/area_test.go:1276`), which the affected-set lens left open: its script outlives the start until the test releases it, and the subtest wants the sleeper gone afterwards, so the race cannot fail it.
