# Cut creelcli tests to one broad tented flow and fewer, larger tests

`internal/creelcli` ran far over its default 60 s package budget in the tmux-tier tests.
Nearly all of it was the three tented smoke rigs, each starting its own hub, broker, tenter approval and daemon.
This change restructures the package's tests along the lines of loomcli, gatecli and reedcli: fewer, larger tests.

## What changes

- The tented smoke rigs are now one flow, `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` in `smoke_broker_test.go`.
  It runs over one hub, one tenter approval and one built daemon.
  Its first part is the former reed-through-the-broker test.
  It then calls `checkGatedKindsRunOnTheHost` (`smoke_broker_hostruns_test.go`) and `checkGitReachesTheHostThroughTheShim` (`smoke_broker_gitshim_test.go`) as subtests, each from the branches the one before left.
  The two files no longer hold tests of their own, only the steps and the rig helpers.
- The shim's latency measurements (median of 20 runs of a passed `git rev-parse` and of a brokered commit) are dropped.
  They only logged figures and asserted nothing.
- `goclient_test.go`, `hookread_test.go`, `slackbridge_test.go` and `tenting_test.go` fold their narrow tests into one test per family with subtests.
- `smokePollTick` (200 ms) replaces the one-second pane poll in `smoke_helpers_test.go` and the separate `brokerPollTick`.
- `brokerKeepWarmCap` goes from 5 s to 3 s, so a tented call that waits out the cap costs less.
- `PATTERN-strand-broker.md` and `PATTERN-tent-git-writes.md` name the new test and its steps under End to end.

No production code changes.

## Design decisions

- Tented corners already held below the smoke tier are not repeated in the flow, which keeps one tented call per step:
  it proves the call crosses the broker and runs on the host, and that the broker refuses a strand of another role.
  Dropped from the flow: the merge fast-forward, abort to another start, continue after a reset, merge with HEAD naming another branch, and a reset refused for an origin branch with commits of its own or for HEAD naming another branch.
  These are held at lower tiers by `TestHostMerge_StepsActOnTheOwnBranchOnly` (`internal/fabricengine/broadhostmerge_linux_test.go`) and `TestResetForTent_MovesOnlyTheOwnBranch` (`internal/webstercli/hostreset_test.go`).
- The flow's join of a live run by id past the cap is dropped.
  The cap exit that names the run stays asserted by the second start, the join by id stays driven by the join of the dead run, and the broker's join of a live run is held by `internal/strandbroker/decide_test.go`.
- The only tented `git reset --hard` through the shim went with the continue-after-reset step.
  The shim's reset is held by `internal/gitshim/read_test.go` and `run_test.go`, and the host's by `broadhostgitrequest_linux_test.go`.
- The 3 s keep-warm cap rests on one measurement, recorded in the comment on `brokerKeepWarmCap`:
  under a load that slowed the flow by over a third, a brokered start's host runner registered 0.2 s after the call.
- The git step counts served operations as differences, because the daemon's log now holds the operations of earlier steps.

## To check by hand

- Not confirmed: that `internal/creelcli` now runs within the default 60 s package budget in the tmux tier on its own.
  No timing of the final tree on an idle host was taken, and the last timed run alone was still over 60 s, though on a loaded host.
  Run the package in that tier on an idle host and read the flow's and the package's times.
  If it is over 60 s, the heaviest remaining step is `AConflictIsStagedAndContinued` in `smoke_broker_hostruns_test.go`; its conflict, stage and continue corners are also held at tier 1.
- No `package_budget_exempt` entry exists for `internal/creelcli`, and none is added.

## Merge danger

**Door:** two-way
**Blast radius:** creelcli
