# Card 17 — tented-merge-task-e2e

**Create:**
- `plan:internal/creelcli#brokerHub.addWorktreeStrand` -> `func (h *brokerHub) addWorktreeStrand(t *testing.T, slug, role string) string`
- `plan:internal/creelcli#TestSmokeTentedMergeTaskRunsItsStepsOnTheHost` -> `func TestSmokeTentedMergeTaskRunsItsStepsOnTheHost(t *testing.T)`

**Uses:**
- `internal/creelcli#newBrokerHub`
- `internal/creelcli#brokerHub.approveTenter`
- `internal/creelcli#brokerHub.startBuiltDaemon`
- `internal/creelcli#brokerHub.startTented`
- `internal/creelcli#brokerHub.tented`
- `internal/creelcli#brokerHub.addPairStrand`
- `internal/creelcli#TestSmokeTentedCallerReachesReedOnlyThroughTheBroker`
- `plan:internal/testkit/lymbin#ApproveTenter`
- `plan:internal/strandbroker#KindFabricMerge`
- `plan:internal/strandbroker#KindWebsterReset`
- `plan:internal/tenting#CodeStoreEnv`
- `plan:internal/tenting#WorktreeEnv`
- `internal/strandbroker#RunDir`
- `internal/strandbroker#ReadRunRequest`
- `internal/creelcli#brokerRunDirs`
- `internal/creelcli/doc.go`

**After:**
- `13-broker-run-host-kinds`
- `14-fabriccli-in-tent-code-store`
- `16-creel-daemon-stage-sweep`

**Intent:**
D10's tier-2 end-to-end acceptance criterion: a tented merge task's steps and Master's report-head reset reach the host through the gated kinds, on the built binary, the creel daemon and a real tenter.
`TestSmokeTentedMergeTaskRunsItsStepsOnTheHost`, tier2, in `internal/creelcli`, sits beside `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker` and builds on its rig:
`newBrokerHub`, the agent policy approved with `approveTenter`, the host-git policy copied into `tenting.HostGitConfigDir` and approved with `lymbin.ApproveTenter`, and the daemon from `startBuiltDaemon`.
It adds, from the host with the built binary, a beam pair and a merge task pair `<beam>-merge-in` with `--parent <beam>`, so the task's origin record chains to the beam's parent branch, and commits a diverging change on that parent branch and on the task branch.
`addPairStrand` adds a strand only to the rig's template pair, whose slug is no merge task's, so `addWorktreeStrand` (new) adds a shell strand named `<shortname>:<slug>:<role>` to the reed session of the pair of slug, as `addPairStrand` does for the template pair, and answers its name.
Tented calls run in a strand it adds to the merge task pair as the task's darn writer, and the reset rows in one it adds to the pair holding the seeded webster state as its Master (`websterengine.MerriamStrandRole`), through `startTented` and `tented`.
The rig's pane shell carries no code store, and without `CodeStoreEnv` every verb runs in-process,
so each tented call's argv opens with `tenting.CodeStoreEnv=<the pair's code common dir>` and `tenting.WorktreeEnv=<its worktree>` words, which `startTented` hands to `env`.
Each subtest that expects a gated run also asserts that a run directory new since the call (`brokerRunDirs`) holds a request of the expected kind, read with `strandbroker.ReadRunRequest` under `strandbroker.RunDir`,
so a call that ran in-process fails it.
Subtests, each asserting refs read on the host after the call:
- a tented `lym fabric merge-in` through `fabric-merge` conflicts, leaving the path's stages in the index, markers in the worktree and `MERGE_HEAD` naming the source;
  `lym fabric merge-stage <path>` and `lym fabric merge --continue` then land a two-parent merge commit on the task's branch, with the host-git policy in force;
- a fast-forward `merge-in` and a clean non-fast-forward `merge-in` (two-parent commit in the same run) succeed;
- an abort succeeds, and an abort after the test rewrote the record's `warp_start` to an older commit refuses with the branch unchanged;
- after a tented `git reset --hard` during a conflicted merge, a tented `merge --continue` makes no commit;
- with the worktree's HEAD pointed at another task's branch during a run, neither kind moves that branch;
- a `fabric-merge` request from a strand that is not the merge task's writer refuses;
- from a strand named as the worktree's Master, `lym webster reset --to report-head --batch 1` over a seeded webster state and report runs as a `webster-reset` run and moves origin's branch and the task branch;
  with origin's branch holding a commit the own branch lacks it refuses with origin and the branch unchanged;
  and a `webster-reset` request from a session other than Master refuses.
It skips off Linux, without tmux and without Landlock, as its neighbour does, and adds nothing to a tier0 run.

**Commit:** 17: Hold the tented merge task and Master's reset end to end
