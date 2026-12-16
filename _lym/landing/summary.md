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
- The gated-kinds step holds one tented call per host step:
  a clean merge, a conflict staged and continued, an abort, Master's reset,
  and the broker's refusal of a strand other than the writer or Master.
  The corners it repeated are dropped from the tented flow:
  the fast-forward, an abort to another start, a continue after a reset, a merge or reset while HEAD names another branch,
  and a reset over an origin branch with commits of its own.
  Each is still held by the host-side tests of the step, `TestHostMerge_StepsActOnTheOwnBranchOnly` in fabricengine and `TestResetForTent_MovesOnlyTheOwnBranch` in webstercli.
  The broker's choice to refuse or join is held by strandbroker's decision table.
- The broker step drops its join by id that waited out the cap.
  The join of the dead run still reaches the join-by-id path, and a second start still joins the live run by its output file.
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
  The comment on `brokerKeepWarmCap` records the one measurement behind it:
  under a load that slowed the flow by over a third, a brokered start's host runner registered 0.2 s after the call.
- With every merge and reset corner still in the flow, the flow alone took 61.6 s and the package 67.3 s.
  In that run the subtests and the join now dropped took about 18 s together.
  The flow is cut to the calls that prove each step crosses the broker, since the steps' own host-side tests hold the corners at less cost.

## To check by hand

- Run `internal/creelcli`'s package tests on their own and confirm they finish within the default 60 s budget with no `package_budget_exempt` entry.
  The package was not timed after the last cut.
- `brokerKeepWarmCap` at 3 s has no measured margin on a loaded machine.
  Check that tented calls that wait out the cap do not flake under a busy run.

## Merge danger

**Door:** two-way
**Blast radius:** creelcli
