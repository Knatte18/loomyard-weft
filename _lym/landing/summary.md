# Cut creelcli tests to few broad flows over one hub

`internal/creelcli` ran far over its 60 s package budget, almost all of it in the tented smoke rigs.
Each rig started its own real broker, tenter approval and daemon on a hub of its own.
The package's tests are now restructured the way the loomcli, gatecli and reedcli tests were cut.
No production code changes.

## What changes

- The three tented smoke rigs become one flow, `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` in `smoke_broker_test.go`.
  It runs over one hub, one tenter approval and one daemon.
  The caller-through-the-broker checks run first.
  Then come two subtests: the merge-task steps and the report-head reset on the host, and a tented session's git through the shim.
- The two latter flows are no longer tests of their own.
  `checkGatedKindsRunOnTheHost` in `smoke_broker_hostruns_test.go` and `checkGitReachesTheHostThroughTheShim` in `smoke_broker_gitshim_test.go` are steps that take the shared hub.
  The hub is set up once with the host git policy approved and the loaded keep-warm cap for the writer, merriam and driver roles.
- Coverage of the paths the rigs reached is kept: a tented caller reaching reed only through the broker, tented merge steps on the host, and tented git through the shim.
- The narrow tests of `goclient_test.go`, `hookread_test.go`, `slackbridge_test.go` and `tenting_test.go` fold into one test per family, with the old tests as subtests.
- The shim's latency and brokered-commit timing subtest is dropped, with its helpers `medianOfRuns` and `timedCommit`.
  Its logged figures asserted nothing.
  Its two checks go with it: that `command -v git` resolves to the shim, and that the daemon served exactly the timed runs' commits.
  The shim's resolution on PATH stays covered by the git step's calls, which run with the shim directory first on PATH.
- Fixed waits are cut:
  - `brokerKeepWarmCap` goes from 5 s to 3 s;
  - the pane poll in `awaitPane` ticks every 200 ms instead of every second;
  - the shared `smokePollTick` replaces `brokerPollTick`.
- `PATTERN-strand-broker.md` and `PATTERN-tent-git-writes.md` name the renamed test and the two step functions.

## Design decisions

- The flow shares one hub, so its subtests run in order, each from the branches the one before left, and none runs in parallel.
  The flow sets `HOME` and `XDG_STATE_HOME`, as the separate rigs did.
- The daemon's log now holds the operations of earlier steps.
  The git step therefore counts served stages and commits as a difference against a count taken before its own calls.
- The 3 s cap is meant to be shorter than the old 5 s while leaving the host's brokered start room to register.
  The comment on `brokerKeepWarmCap` records two measurements, with no before and after figures for the 5 s to 3 s change itself:
  the host's runner registered 0.2 s after the call was typed, and the flow took 76 s instead of 56 s when run beside the reed engine's own tmux tests.

## To check by hand

- Run `internal/creelcli` in tier 2 on its own and confirm it finishes within the default 60 s package budget with no `package_budget_exempt` entry.
  This was not run here.
  The only timings in the diff are the comment's: 56 s for the flow alone and 76 s beside the reed engine's tmux tests.
  The 76 s is over the budget, so check the package under the load it runs in.
- `brokerKeepWarmCap` at 3 s has no measured margin on a loaded machine.
  Check that tented calls that wait out the cap do not flake under a busy run.

## Merge danger

**Door:** two-way
**Blast radius:** creelcli
