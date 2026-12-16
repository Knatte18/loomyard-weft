---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/creelcli/smoke_broker_test.go#TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker
    summary: The 60 s package budget the acceptance asks for is not shown after the cut, and a tier2 run on this tree took 147.4 s, then 97.5 s alone with the flow at 91.0 s, under 53% foreign CPU load.
    fix: "Time the package on this branch with `lym gate test ./internal/creelcli --tier 2` on a host with no other gate work, and read the flow's and the package's times from the run's log. If the package is within 60 s, replace the change description's To-check-by-hand line that says the package was not timed after the last cut with the after figures (flow and package), beside the 61.6 s / 67.3 s before figures its Design decisions section already quotes. If it is over 60 s, cut the flow further; the heaviest remaining step is `AConflictIsStagedAndContinued` in internal/creelcli/smoke_broker_hostruns_test.go (22.6 s loaded, 7.9 s in the re-run), whose conflict, stage and continue corners `TestHostMerge_StepsActOnTheOwnBranchOnly` in internal/fabricengine/broadhostmerge_linux_test.go also holds at tier 1. Unverified: whether that step's time is host-side merge work or waiting at a cap; the log gives only its total."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The change description's To-check-by-hand section says the 3 s cap has no measured margin on a loaded machine, which contradicts its own Design decisions bullet and the brokerKeepWarmCap comment, both of which record a loaded measurement.
    fix: "In _lym/landing/summary.md, under `## To check by hand`, replace the bullet saying `brokerKeepWarmCap` at 3 s has no measured margin on a loaded machine with one that states the recorded margin: under a load that slowed the flow by over a third, a brokered start's host runner registered 0.2 s after the call, against the 3 s cap. Drop the bullet if nothing remains to check by hand."
---

### [MEDIUM] The package's 60 s budget is not shown after the last cut

**Location:** `internal/creelcli/smoke_broker_test.go#TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker`

**Issue:** The decision record's Acceptance asks that `internal/creelcli` run within the default 60 s package budget in tier2 on its own.
The amendment `afd9d64` exists to get there: its message says the merged flow still ran 61.6 s alone.
The change description's Design decisions section gives that before figure and says the dropped subtests and join took about 18 s.
Its To-check-by-hand section then admits the package was not timed after the last cut.
So the expected improvement comes with no after figure.

I ran `lym gate test ./internal/creelcli --tier 2` on the branch tip.
All 171 tests passed, but the package took 147.4 s.
The gate's alone re-run took 97.5 s, with `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` at 90.97 s and `AMergeTaskAndMastersResetRunTheirStepsOnTheHost` at 31.29 s of that.
The gate says other work kept 53% of the host's CPU busy during the re-run and calls the time unconfirmed.
That is why this finding is MEDIUM, not BLOCKING.
Still, the acceptance is not shown either way, and the only figure on the current tree is over budget.

### [LOW] The change description contradicts itself on the cap's measured margin

**Location:** `_lym/landing/summary.md`

**Issue:** The Design decisions section says the comment on `brokerKeepWarmCap` records the one measurement behind the 3 s cap, taken under a load that slowed the flow by over a third.
The comment at `internal/creelcli/smoke_broker_test.go:54-56` records it.
The To-check-by-hand section says the 3 s cap has no measured margin on a loaded machine.
Both cannot hold.

The carried-over open finding `short-keepwarm-cap-unmeasured-margin` is answered by the code.
The comment now states the measured quantity: the host runner's registration, 0.2 s after the call under load, against the 3 s cap.
In my loaded run above, the flow's cap-waiting steps also passed.
What remains is this stale line in the description.

## Rejected

- Dropping the tented corners from `checkGatedKindsRunOnTheHost` (fast-forward, abort to another start, continue after a reset, HEAD on another branch for merge and reset, origin branch with its own commits) is not a loosened check. Each is held, with assertions no looser, by `TestHostMerge_StepsActOnTheOwnBranchOnly` (`internal/fabricengine/broadhostmerge_linux_test.go:147,306,338,358`) and `TestResetForTent_MovesOnlyTheOwnBranch` (`internal/webstercli/hostreset_test.go:264,272`). One tented call per step still proves the broker crossing.
- Losing the only tented `git reset --hard` through the shim, which the dropped continue-after-reset subtest used as setup, is not a coverage gap of the tented git path. The shim's reset is held by `internal/gitshim/read_test.go` and `run_test.go`, and the host's by `broadhostgitrequest_linux_test.go` (`AHardResetEndsAConflictedMerge`). The broker transport is the same one the git step's stage and commit calls drive end to end.
- Dropping the live join by id past the cap: the join-by-id verb is still driven by step 4's join of the dead run (`smoke_broker_test.go:742`). The cap exit that names the run is still asserted by the second start (`smoke_broker_test.go:726`). The broker's join of a live run is covered by `strandbroker/decide_test.go:304`.
- The rewording of the `brokerKeepWarmCap` comment is no quoted figure whose measured case changed. The figure it quotes, the runner's registration delay, is measured on the brokered start, which the amendment does not change.
- Changes in beamcli, dobbyengine, battencli and `cmd/lym/filelength_test.go` come from merge `6cdb0f456` of the parent. They are not this task's work and are no subject.

## Focus departures

- "internal/creelcli/goclient_test.go, hookread_test.go, slackbridge_test.go, tenting_test.go: after folding narrow tests into broad ones, does each folded test still check what its name says, with no assertion dropped or loosened?" These folds belong to the settled side: the settle record's patch matches `102fecdc..755702d`, and the amendment `afd9d64` does not touch them. The rubric limits an amendment round to what changed since the settle, so I read them in the diff and raised nothing on them.
- "Changes outside internal/creelcli in the amendment diff (beamcli, dobbyengine, pairteardown, battencli, pattern/*.md, cmd/lym/filelength_test.go)": the non-pattern files come from the parent merge and are not reviewed. The `pattern/*.md` edits are on the settled side and unchanged by the amendment. They still name the flow and its steps correctly.
