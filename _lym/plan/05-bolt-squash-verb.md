# Card 5 — bolt-squash-verb

**Create:**
- `plan:internal/fabricengine#BoltSquashOutcome` -> `type BoltSquashOutcome string`
- `plan:internal/fabricengine#BoltSquashed` -> `const BoltSquashed BoltSquashOutcome = "squashed"`
- `plan:internal/fabricengine#BoltSquashNothing` -> `const BoltSquashNothing BoltSquashOutcome = "nothing to fold"`
- `plan:internal/fabricengine#BoltSquashLeaseRefused` -> `const BoltSquashLeaseRefused BoltSquashOutcome = "lease refused"`
- `plan:internal/fabricengine#BoltSquashRefused` -> `const BoltSquashRefused BoltSquashOutcome = "refused"`
- `plan:internal/fabricengine#BoltSquashFailed` -> `const BoltSquashFailed BoltSquashOutcome = "failed"`
- `plan:internal/fabricengine#BoltSquashFold` -> `type BoltSquashFold struct`
- `plan:internal/fabricengine#BoltSquashResult` -> `type BoltSquashResult struct`
- `plan:internal/fabricengine#Bolt.Squash` -> `func (b *Bolt) Squash(now time.Time, opts SyncOptions) (BoltSquashResult, error)`
- `plan:internal/fabricengine#BoltSquashKey` -> `const BoltSquashKey = "bolt_squash"`
- `plan:internal/fabricengine#boltSquashRead` -> `type boltSquashRead struct`
- `plan:internal/fabricengine#runBoltSquashOwedPush` -> `func runBoltSquashOwedPush(env *runEnv, action fabriccore.Action) (fabriccore.Produced, error)`
- `plan:internal/fabricengine#runBoltSquashImport` -> `func runBoltSquashImport(env *runEnv, action fabriccore.Action) (fabriccore.Produced, error)`
- `plan:internal/fabricengine#runBoltSquashPush` -> `func runBoltSquashPush(env *runEnv, action fabriccore.Action) (fabriccore.Produced, error)`
- `plan:internal/fabricengine#squashHooks` -> `type squashHooks struct`
- `plan:internal/fabricengine#SetSquashHooks` -> `func SetSquashHooks(b *Bolt, afterPull func(), beforeImport func([]fabriccore.ChainCommit) []fabriccore.ChainCommit, beforePush func())`
- `plan:internal/fabricengine_test#TestBoltSquash_FoldsOriginAndRealignsBothClones` -> `func TestBoltSquash_FoldsOriginAndRealignsBothClones(t *testing.T)`
- `plan:internal/fabricengine_test#commitFileAt` -> `func commitFileAt(t *testing.T, dir, rel, content string, at time.Time) string`
- `internal/fabricengine/broadsquash_test.go`

**Edit:**
- `internal/fabricengine#Bolt`
- `internal/fabricengine#runnerRegistry`
- `internal/fabricengine#outcomeClassOf`
- `internal/fabriclayout#KindRemoteBranchUpdated`
- `internal/fabricengine_test#builderCallCap`
- `cmd/lym#destructiveGuardAllowlist`
- `cmd/lym#destructiveGuardMutatingResultTypes`
- `internal/fabricengine/doc.go`

**Uses:**
- `internal/fabricengine#Bolt.Pull`
- `internal/fabriccore#ActionBoardPull`
- `internal/fabricengine#runBoardPull`
- `internal/fabricengine#Bolt.PushRecorded`
- `internal/fabricengine#firstParentChain`
- `internal/fabricengine#originNamespaceAt`
- `internal/fabricengine#ReconcileOrigin`
- `internal/fabricengine#OriginRefNamesAt`
- `internal/fabricengine#runRule`
- `internal/fabriclayout/doc.go`
- `internal/fabricengine#snapshotReader`
- `plan:internal/fabriccore#BoltSquashRule`
- `plan:internal/fabriccore#BoltSquashVerdict`
- `plan:internal/fabriccore#ActionBoltSquashOwedPush`
- `plan:internal/fabriccore#ActionBoltSquashImport`
- `plan:internal/fabriccore#ActionBoltSquashPush`
- `plan:internal/fabriccore#SquashedChain`
- `plan:internal/gitrepo#Repo.ImportChain`
- `internal/hubforge#NewOneRepoHub`
- `internal/hubforge#CloneSecond`
- `internal/hubforge#Hub.BoardDir`
- `internal/fabricengine_test#newBroadHub`
- `internal/fabricengine_test#syncGit`
- `internal/fabricengine_test#refAt`
- `internal/fabricengine_test#requireSyncTip`
- `internal/fabricengine_test#headBranch`

**After:**
- `2-squash-fold-rule`
- `3-history-rewrite-writes`
- `4-realign-reflog-expiry`

**Intent:** Add the squash verb, D5 steps 1 to 5, in a new `internal/fabricengine/boltsquash.go`, the one file that rewrites the board branch's history (D1).
The engine decides none of the verb's outcomes: `fabriccore.BoltSquashRule` (card 2) decides them from a snapshot, and the engine reads the snapshot's fields and runs the rule's actions (PATTERN-fabric-core).

`Bolt.Squash(now, opts)` returns a `BoltSquashResult`.
Its first field is the embedded `fabriclayout.MutationRecord`, as `CloneResult` embeds it, and the verb copies its one `*Mutations` recorder's `Snapshot()` into it on every return.
The rest of the result is its `Outcome`, its `Folds` (one `BoltSquashFold{Value, Commits}` per folded group), `OldTip` (the read tip), `NewTip` (the pushed tip, empty when none), and `Losses` (the `[]ReplayLoss` its push's and its pulls' replays lost or refused, taken from the same recorder through `TakeReplayLosses`, for its caller to record as `beamcli`'s `pullBolt` does).
Fabric returns these as facts and imports nothing above it (PATTERN-fabric-boundary).

The run. `Bolt.Squash` builds the recorder `rec` and a `boltSquashRead`, which registers its pure field reads (the fetch, the tips, the chain, the chain read back) on `newSnapshotReader("", nil)` as `boltPullRead` does for the Bolt pull, and keeps no memo.
It builds `env := newRunEnv(nil, nil, rec, reader)`, sets `env.sync = opts` as `pull.go:195` does, and runs `runRule(fabriccore.BoltSquashRule, fabriccore.BoltSquashRule(fabriccore.Snapshot{}), reader, nil, env, nil)`, which takes no lock, and builds the result from `fabriccore.BoltSquashVerdict` of the snapshot it returns.
`SyncOptions`, `now`, the board path and the rendered switch key reach the snapshot as the first field the rule asks for, which the reader publishes before any other read; the key is `configengine.KeyName("fabric", BoltSquashKey)` (PATTERN-config-key-names), and this card creates `BoltSquashKey`, which card 8's config field is named by.
The owed push, the pull and the closing pull change state, so the rule lists each as an action and reads its result from `snapshot.Outcomes`; no field reader runs one.

The rule asks, and the engine answers, in D5's order:
1. With `opts.SkipGit` or `opts.SkipPush` set the rule asks for nothing more and the verdict is `BoltSquashFailed`, whose error names the switch that held the squash and that nothing was read or pushed.
   The day stays open and the event line stays true, since a held squash read no chain.
   The dobby retries a failed attempt hourly, so a hub that holds its pushes this way logs one failed attempt an hour and records one event a day, as for any outcome that leaves the day open.
2. The owed push: the rule lists one `fabriccore.ActionBoltSquashOwedPush` with `Path` set to the board path, run by `runBoltSquashOwedPush`, which calls `NewBolt(action.Path).PushRecorded(env.sync, env.rec)` as the existing push does, with its own locks, so any commit the board owes origin reaches it and its replay losses reach `Losses`.
   Then the pull: the rule lists `fabriccore.ActionBoardPull` with `Path` set to the board path, run by the existing `runBoardPull`, which calls `NewBolt(action.Path).Pull(env.sync, env.rec)`, so a Bolt that only trails origin is fast-forwarded.
   The `runBoardPull` runner holds no hook, so the `afterPull` hook runs when set at the start of the tips field's reader, which the rule asks for right after the pull outcome and before the fetch.
   A failed owed push ends the attempt as `BoltSquashFailed` with that outcome's error, and a pull outcome whose `Produced.Pulled` holds a `Skip` or an `Err` ends it as `BoltSquashFailed` with the error or the skip's detail.
3. The tips: the reader fetches, then reads the local branch's tip and its upstream's (`Repo.CurrentSHA`, `Repo.UpstreamSHA`).
   Two different commits end the attempt as `BoltSquashFailed`, naming both and that a later attempt pushes and pulls again; equal ones are the read tip.
   This guard keeps a rebuild of the local tip from being leased on origin's tip, which would drop origin's newer board commits.
4. The read tip's chain, read through `firstParentChain`, then the rule's own `fabriccore.PlanBoltSquash(chain, now)`.
   No group ends the attempt as `BoltSquashNothing` with `OldTip` set and rewrites nothing.
5. Otherwise the rule lists one `fabriccore.ActionBoltSquashImport` carrying the chain to write and the kept prefix's last commit in the action's own fields (card 2), run by `runBoltSquashImport`: it takes the action's `fabriccore.SquashedChain` result, lets the `beforeImport` hook rewrite it when set, and calls `Repo.ImportChain` for everything past the kept prefix, from the prefix's last commit or as a root when the prefix is empty.
   The new tip's chain, read back through `firstParentChain`, goes to the rule, which runs `fabriccore.CheckSquashedChain`; its error ends the attempt as `BoltSquashFailed` with nothing pushed (D3).
   - Any mismatch but the one below names the way forward: nothing was pushed, a later attempt meets the same rebuild, so turn `fabric.bolt_squash` off from the prime worktree and file a bug note naming the mismatch.
   - A `fabriccore.ErrBoltSquashBaselineSkew` names its own way forward: nothing was pushed, and the squash holds until a commit newer than the skewed one ages past the cutoff; turn `fabric.bolt_squash` off from the prime worktree to stop the hourly attempts meanwhile.
     That case is clock skew in real data, not a bug, and a quiet board keeps meeting it, since the baseline's last commit changes only when a newer commit crosses the cutoff.
6. The rule then lists one `fabriccore.ActionBoltSquashPush` carrying the read tip and the new tip in the action's own fields (card 2), run by `runBoltSquashPush`: the `beforePush` hook when set, then `Repo.UpdateRemoteBranchLeased(originRemoteName, branch, newTip, readTip, ns)`, the branch from `Repo.HeadRef` and `ns` from `originNamespaceAt`, so both layouts take the same path and fabric never spells the records namespace.
   Right after the push lands the runner appends `fabriclayout.KindRemoteBranchUpdated` to `rec`, naming the board ref and the new tip.
   `outcomeClassOf` reads `gitrepo.ErrLeaseRejected`, a bare sentinel that does not wrap `gitrepo.ErrPushRejected`, as the new `fabriccore.OutcomeLeaseRejected`, in a case placed before the `ErrPushRejected` case; no other code in the engine or the core sees the git error.
   The rule's verdict turns `OutcomeLeaseRejected` into `BoltSquashLeaseRefused` with the lease error, which a later attempt rebuilds past.
   It turns every other class but done, whatever `outcomeClassOf` gives the push error, into `BoltSquashRefused` with git's message and the way forward: let origin accept a leased force-push of the board ref, or turn `fabric.bolt_squash` off from the prime worktree.
   The recorded entry's kind documents a leased push that moved a task branch, so its doc comment in `internal/fabriclayout/mutation.go` gains the board branch.
7. The closing pull: once the push outcome is in the snapshot the rule lists a second `fabriccore.ActionBoardPull`, which `runBoardPull` runs as `Pull` again, so the Bolt realigns through the realign verdict and, through card 4's step, expires its reflog entries.
   The push already landed, so the verdict is `BoltSquashed` either way; the closing pull's `Produced.Pulled` error or skip is returned as the error, naming that the next pull realigns the board.

Steps 3 to 6 hold no board write lock, no push lock and no pause admission, so an unreachable host or a hub pause blocks no board write.
The dobby reads the hub's pause once, at the attempt's start (card 7); a pause taken mid-attempt meets the verb only at the process's pause gate on each of its network calls.
A board commit made between steps 3 and 7 is no loss: either its push reaches origin first and the lease refuses the squash, or the squash lands first and the realign replays the commit.

Bound: the force-push replaces origin's board branch only while origin holds the read tip, and only with a tip `CheckSquashedChain` passed, whose tree equals the read tip's tree.
The verb is reached only from the prime dobby's daily job, behind the default-off `fabric.bolt_squash` switch; nothing else calls it.

`Bolt` gains the field `squash squashHooks`, whose `afterPull`, `beforeImport` and `beforePush` fields are nil in production.
`SetSquashHooks` in `internal/fabricengine/export_test.go` sets them for the flow test, and that file's header comment, which lists every hook it exposes, names the squash hooks.
The three new runners join `runnerRegistry` in `runners.go`, one per new action kind, beside the existing `ActionBoardPull` runner.
`boltsquash.go` holds the banned token `.UpdateRemoteBranchLeased(`, so it joins `destructiveGuardAllowlist` in `cmd/lym/destructiveguard_test.go`, with the reason that its one call is the leased push of the board's squashed history, refused by git whenever origin moved off the tip the verb read and verified.
`BoltSquashResult` embeds `MutationRecord`, so it joins `destructiveGuardMutatingResultTypes` in the same file with the row `{"BoltSquashResult", "internal/fabricengine/boltsquash.go"}`.
`fabricengine/doc.go` gains a paragraph on `boltsquash.go`: the one file that rewrites the board branch, its steps, its locks and that exemption.
Its sentence that destroy.go is the one file that performs a destructive primitive is rewritten to name `boltsquash.go`'s allowlisted leased push beside it.

The builder-call cap. `builderCallCap` in `internal/fabricengine/builderbudget_test.go` already equals the package's builder calls, and the flow test below adds `hubforge.NewOneRepoHub` and `hubforge.CloneSecond` calls.
The cap rises by exactly the builder calls `TestBoltSquash_FoldsOriginAndRealignsBothClones` adds, because the two-layout flow test is required and the verb's outcomes are tested as rows of `TestBoltSquashRule` in `fabriccore`, so no other engine test of them is added.
The const's comment names that flow test as the reason.
Card 8 adds no builder call.

Test: `TestBoltSquash_FoldsOriginAndRealignsBothClones` in the new `internal/fabricengine/broadsquash_test.go`, which is tier1, with the subtests `TwoRepositories` (`newBroadHub`) and `OneRepository` (`hubforge.NewOneRepoHub`), run one after the other.
Each takes a second clone through `hubforge.CloneSecond`.
`commitFileAt` commits a file at a given author and committer date, setting the dates and `gitkit.FixtureGitEnv` as `commitTwin` does.
The fixture's own board commits are dated at its build, so the test dates its commits after them: base is `time.Now()`, and the first clone commits one file a day on days base+1 to base+13, two on base+4, and pushes through `Bolt.Push`.
The second clone catches up through `ReconcileOrigin`. Every call passes `SyncOptions{}`. Then:
- **Diverged.** An `afterPull` hook commits one board file in the first clone without pushing it.
  `Squash(base+10d)` returns `BoltSquashFailed`, and origin's board ref, named through `OriginRefNamesAt` and read with `git ls-remote`, is unchanged.
- **Check.** With `afterPull` cleared, a `beforeImport` hook changes the message of the chain's last commit.
  `Squash(base+10d)` returns `BoltSquashFailed` with an error naming `fabric.bolt_squash`, and origin's board ref stands at the first clone's pushed tip, which step 2 pushed the Diverged commit to.
- **Lease.** With `beforeImport` cleared, a `beforePush` hook commits and pushes one board commit from the second clone.
  `Squash(base+10d)` returns `BoltSquashLeaseRefused` and an error matching `gitrepo.ErrLeaseRejected`, and origin's board ref stands at the second clone's commit.
  The hook is then cleared, and the first clone pulls, so its board chain now holds the second clone's commit.
  The test reads that chain here, every commit of it, the fixture's own included, as the reference chain.
- **Baseline.** `Squash(base+10d)` returns `BoltSquashed` with one fold, `baseline`, holding every commit before day base+3.
  The result's mutation entries include one `KindRemoteBranchUpdated` naming the new tip.
  The test keeps origin's chain after this squash.
- **Days.** `Squash(base+13d)` returns `BoltSquashed` with the folds of days base+3, base+4 (two commits) and base+5, in order.
  Origin's first-parent chain then runs: the baseline commit with the same SHA the first squash pushed, one commit per folded day carrying its `Lym-Bolt-Squash` trailer, then every commit of the reference chain from day base+6 on, the Diverged and Lease commits included, with its tree, message, author and committer, with their dates, in order.
- The first clone's HEAD and tracking ref equal origin's new tip.
- **Replay.** The second clone commits one board file without pushing, then runs `ReconcileOrigin`: its `HEAD~1` is origin's tip and its HEAD changes only that file (`requireSyncTip`).
- **Expiry.** In both clones `git rev-list --all --reflog` lists none of the reference chain's SHAs and none of the commits origin held after the first squash but its baseline.
The two layouts run one after the other, since the hooks are fields of each test's own `Bolt` and the layouts share nothing else.

**ImpactSummary:** One new exported verb with its result types and key name, one unexported hook field on `Bolt`, three runners in the registry, one added case of `outcomeClassOf`, one doc sentence of `KindRemoteBranchUpdated`, one export_test setter, one allowlist row, one mutating-result row, one raised builder cap and one rewritten doc sentence; no existing caller changes.

**Commit:** 5: Squash the board branch's history, verified and pushed leased
