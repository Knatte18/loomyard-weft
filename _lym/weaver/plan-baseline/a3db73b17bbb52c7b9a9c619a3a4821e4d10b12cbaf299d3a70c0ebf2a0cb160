# Card 14 — fabriccli-in-tent-code-store

**Create:**
- `plan:internal/fabriccli#tentedCodeStoreRefusal` -> `func tentedCodeStoreRefusal(cmd *cobra.Command) string`
- `plan:internal/fabriccli#runMergeStepTented` -> `func runMergeStepTented(cmd *cobra.Command, loc *lymcwd.Location, step string, paths []string) error`

**Edit:**
- `internal/fabriccli#addWeftVerbs`
- `internal/fabriccli#addMergeVerbs`
- `internal/fabriccli_test#TestSandboxedRoleGuard`
- `contracts/orchrole/role-benches.md`

**Extends:**
- `contracts/stencils/shed/shed-template-driver-guide.md`
- `internal/fabriccli/doc.go`

**Uses:**
- `internal/fabriccli#sandboxedRoleRefusal`
- `internal/creelcli#BrokerDial`
- `internal/shuttleengines#Access`
- `plan:internal/tenting#InCodeStore`
- `plan:internal/shuttleengine#Runner.RunKindWith`
- `plan:internal/strandbroker#KindFabricMerge`
- `plan:internal/strandbroker#MergeStepIn`
- `plan:internal/strandbroker#MergeStepStage`
- `plan:internal/strandbroker#MergeStepContinue`
- `plan:internal/strandbroker#MergeStepAbort`

**After:**
- `10-strandbroker-host-kinds`
- `11-tent-code-store-env`
- `13-broker-run-host-kinds`

**Intent:**
D10's rule for `lym fabric` inside a tent: a verb that writes the code store refuses before any code-store write, naming the host shell, or reaches the host through the broker.

**The guard.** The fabric root's `PersistentPreRunE` (in `addWeftVerbs`) calls `tentedCodeStoreRefusal` before `sandboxedRoleRefusal`, so it covers every subcommand, the orch's included.
It answers "" unless `tenting.InCodeStore` holds for the directory the verb acts in (`verbTargetDir`, the cwd otherwise), so a hardener round's verbs in its sandbox hubs under `.lym/harden-sandbox` still run.
In the code store it answers "" for a reader verb (`readerVerb`: `list`, `pairs`, `status`, `diff`, `shortname` with no argument, `prune` without `--apply`, and `cleanup` without `--apply`) but `cleanup --remote`,
for `commit`, the one weft content verb that writes the records store alone (D11 leaves the records store to the tent), and for the merge task's verbs (`mergeTaskVerb`), which `addMergeVerbs` routes.
The admitted verbs rest on D10's search, from `gitrepo`'s methods that write a common dir's objects, refs or logs to the callers each of these verbs reaches.
`list`, `pairs`, `status`, `diff`, `shortname` with no argument, `prune` without `--apply` and `cleanup` without `--apply` or `--remote` reach none on the code store.
`commit` commits the routing pathspec alone, all of it records paths, and `SpawnDetachedPush` starts no pusher inside a tent.
`cleanup --remote` reaches one even without `--apply`: `CleanupRemoteWarp`'s `FetchWithArgs` writes the code store's objects and tracking refs, so it refuses.
Every other verb refuses: `add`, `remove`, `clone`, `checkout`, `reconcile`, `unwire`, `anchor`, `merge <branch>`, `prune --apply`, `cleanup --apply`, `cleanup --remote`, the teardown child,
and `push`, `sync` and `pull`, since `push` and `sync` push the warp branch and `pull` fetches and moves warp (`internal/fabriccli/weft_verbs.go`'s help of each).
The refusal names the verb and the way forward: the operator runs it from a host shell, and a tented session that needs it stops and reports status: FAILED.
So a tented orch's `lym fabric add` and a darn writer's bench-pair `add`, `remove` and detached `push` refuse here (D10), before `benchPairVerb` reads anything.
What it can now refuse is bounded by `InCodeStore`: outside a tent, or in any repository other than `LYM_CODE_STORE`, nothing changes.

**The merge steps.** In `addMergeVerbs`, `merge-in`, `merge-stage`, `merge --continue` and `merge --abort` check `tenting.InCodeStore` of the worktree first;
there they call `runMergeStepTented`, which builds the brokered runner with `shuttleengines.Access` over `creelcli.BrokerDial(loc)` (fabriccli imports creelcli, which does not import fabriccli),
asks `RunKindWith(KindFabricMerge, loc.WorktreeName, GatedArgs{Step, Paths})`, waits for the run and prints the host's merge envelope fields as its own, exiting 1 on a refusal or a conflict as the in-process verb does.
`merge-in` carries no branch: the host merges the parent branch `lym beam merge-parent` merges, so the argument is not sent, and the help text says a tented merge-in merges the parent branch whatever it names.
No test pins `merge-in`'s help text: a grep of `internal/fabriccli`'s tests for its `Short` and `Long` text finds none.
In any other repository the four run in-process as today.

**Docs.** `doc.go` gains a paragraph on the in-tent rule.
`contracts/orchrole/role-benches.md`, which has a bench's worktree made with `lym fabric add` from the task's worktree, gains that inside a tent the bench pair's `add` and `remove` refuse and the operator runs them from a host shell.
`contracts/stencils/shed/shed-template-driver-guide.md` gains a line after "A crash window outside this list, or one no `lym` verb can repair, escalates by design.":
inside a tent the repairs above that write the code store (`lym fabric remove`, `prune --apply`, `cleanup --apply`, `reconcile`) and a mid-run `merge-in` refuse, so such a repair escalates the same way and the operator runs it from a host shell.

**Test.** `TestSandboxedRoleGuard`, tier0, in `fabriccli_test`, which already runs the fabric command under a parent with the strand name set by `t.Setenv`, gains a subtest that also sets `LYM_TENTED` and `LYM_CODE_STORE`, over a scratch repository whose common dir is the code store and a sandbox repository whose is not, both layouts written by hand with no git process, since a `tier0` test starts no git.
Rows: `lym fabric remove <slug>` refuses before any git call, naming the host shell (the decision record's criterion), with `GIT_TRACE2` pointed at a file the row asserts was never written and the repository's refs unchanged;
`add` from the orch's name refuses; a darn writer's bench `add` refuses; `prune --apply`, `cleanup --remote`, `pull`, `push` and `sync` refuse; `list`, `status` and `commit` pass the guard; the same `remove` in the sandbox repository passes the guard.
It adds about 0.5 seconds to a tier0 run.

**ImpactSummary:** The fabric root's pre-run gains one check that answers "" outside a tent or outside `LYM_CODE_STORE`, and the four merge-task verbs gain a tented branch; every host-shell and sandbox-hub invocation runs as before.

**Commit:** 14: Refuse or route lym fabric's code-store writes inside a tent
