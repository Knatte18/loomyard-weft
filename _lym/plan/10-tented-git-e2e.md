# Card 10 — tented-git-e2e

**Create:**
- `plan:internal/creelcli#TestSmokeTentedGitReachesTheHostThroughTheShim` -> `func TestSmokeTentedGitReachesTheHostThroughTheShim(t *testing.T)`

**Edit:**
- `internal/creelcli#brokerHub.startBuiltDaemon`

**Extends:**
- `internal/gitshim/doc.go`

**Uses:**
- `internal/creelcli#newBrokerHub`
- `internal/creelcli#brokerHub.startTented`
- `internal/creelcli#brokerHub.tented`
- `internal/creelcli#brokerHub.addPairStrand`
- `internal/creelcli#brokerHub.approveTenter`
- `internal/creelcli#TestSmokeTentedCallerReachesReedOnlyThroughTheBroker`
- `internal/testkit/lymbin#ApproveTenter`
- `plan:internal/tenting#EnsureGitShimDir`
- `internal/tenting#CodeStoreEnv`
- `internal/tenting#WorktreeEnv`
- `internal/creelcli/doc.go`

**After:**
- `5-broker-git-verb`
- `7-gitshim-run`
- `8-tenter-shim-grant`

**Intent:**
The tier-2 end-to-end criterion (D1, D3, D4, D5, D7) and the latency figure, on the built binary, a real reed server, the creel daemon and a real tenter.

`TestSmokeTentedGitReachesTheHostThroughTheShim`, tier2, in `internal/creelcli`, beside `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` and on its rig:
`newBrokerHub`, the agent policy approved with `approveTenter`, the host-git policy copied into its config directory and approved with `lymbin.ApproveTenter`, and the daemon from `startBuiltDaemon`.
`startBuiltDaemon` now appends the daemon's stderr to the geometry's `DaemonLogPath`, as creel's own detached start does, so the test reads the daemon's log lines; the existing test that reads that path keeps passing.
The shim directory comes from `tenting.EnsureGitShimDir` of the built binary under the rig's state directory.
Each tented call runs in a strand `addPairStrand` adds to the rig's pair, through `startTented` and `tented`, its argv opening with `PATH=<shim dir>:<the test's PATH>`, `tenting.CodeStoreEnv=<the pair's code common dir>` and `tenting.WorktreeEnv=<its worktree>` words, since the pane's shell carries none of them.
Rows, each asserting refs read on the host after the call:
- `git add` of a new file and `git commit -m` in the worktree land one commit on the pair's branch, and the daemon's log holds the served lines naming the operations;
- `git branch -D` of another branch and `git update-ref` in the code store are refused by the shim, naming the host shell, the refs unchanged;
- a `git commit` in a repository under the worktree's `.scratch/` passes through and lands in that repository, with no new daemon log line;
- a failing `pre-commit` hook stops its commit, the branch unchanged;
- a `pre-commit` hook that runs `git add` lands its staged change in the commit;
- a `commit-msg` hook that rewrites the message lands the rewritten text.

**The figure.** The test also measures, each the median of 20 runs, and logs both with `t.Logf`:
a pass-through `git rev-parse HEAD` in the pair's worktree with no tent, with the shim directory first on PATH and `command -v git` in the measuring shell naming the shim's script, against the real git;
and a brokered `git commit -m` of one changed file from the tented strand, against the real git's commit in a scratch clone, with the daemon's log lines for those runs matching the run count, which the test asserts.
The implementer states the two medians from the test's run in `internal/gitshim/doc.go`, with the machine and the date, as a measurement (the decision record's Figure criterion).
It skips off Linux, without tmux and without Landlock, as its neighbour does, and adds nothing to a tier0 run.

**ImpactSummary:** One new tier-2 test; the daemon helper's stderr now goes to the log path the existing test already reads.

**Commit:** 10: Hold a tented session's git through the shim and the broker end to end
