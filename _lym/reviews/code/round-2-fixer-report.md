---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit `7158a471e`: `internal/orchcli/accountrenew_test.go` turns `TestMoveAccountVerb_LeavesTheOrchAloneWhileTheStartingProcessStillRuns` into the table-driven `TestMoveAccountVerb`, both rows through `clihelp.Execute(h.cli.moveAccountCmd(), ...)` with `--on-failed-check`.
  - Row one, `AStartingProcessThatStillRunsLeavesTheOrchAlone`: `--after-pid` is `os.Getpid()`; wants a non-zero exit whose output holds "still runs", and no renewal, start spec, removal or spawn.
  - Row two, `ANoStartingProcessRelaunchesTheOrchOnAFailedCheck`: `--after-pid 0`; wants exit 0, renewals `[{guid: "g1"}]`, one resume start spec, `g1` removed and one spawn.
- Red-check of `TestMoveAccountVerb`: with `moveaccount.go` `RunE` calling `c.moveAccount(onFailedCheck)` instead of `c.moveAccount(!onFailedCheck)`, tier0 failed row two with `renewals = [{guid:g1 always:true}]; want [{guid:g1 always:false}]`, and row one passed.
  The break was restored, and `git diff` then showed only the test file.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
