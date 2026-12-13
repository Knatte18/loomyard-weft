```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each output, key, file shape or behaviour a card changes: who reads or asserts it, and which cards cover it.

**Per change: the set found, and the cards that cover it**

- **Card 4, `Repo.MergeTree` gains a tent branch.**
  - Callers: `websterengine/gitwrap.go:202`, `fabricengine/destroy.go:1031`, `landingchain.go:69` and `:101`, `parenttips.go:199` and `:327`.
  - Covered by card 4: all six are named, by site or by file.
- **Card 7, the gate's resolvers move to `destroygate.go`.**
  - Other references to the moved names: only research snapshots under `docs/research/` (`plandag-wv-split.md`, `calls.tsv`). Those record past runs and are not bound.
  - `cmd/lym/filelength_test.go:39` (the `destroy.go` entry at 2953): covered by card 7.
- **Card 9, the `Broker` interface gains `StartKindWith`.**
  - Implementers: `strandbroker.Client` (`client.go:42`) and the test's `fakeBroker` (`brokered_test.go:56`). There are no others.
  - Covered by card 9.
- **Card 10, `RunRequest` gains `Step`, `Paths` and `Batch`.**
  - Writer: `spawnRunner` (`handlereffects.go:123`), covered by card 10.
  - Reader: `loomcli/brokerrun.go:73` with `runBrokered`, covered by card 13.
  - Reader: `handlerfacts.go:162-168`, which builds the live-run facts and copies only `Kind`, `Worktree`, `Attempt`, `Starter` and `Envelope`. Not covered.
  - The facts struct (`facts.go:47-55`, `:129-130`) and `liveRunToJoin` (`decidestart.go`) decide which run a start joins. Not covered.
- **Card 11, the tented env gains `LYM_WORKTREE` and `LYM_CODE_STORE`.**
  - Builder: `tentConfinement`, whose callers are `tenter.go:145`, `:485` and `:608`. Covered by card 11.
  - Exact-line assertions in `shuttleengine/tenter_test.go`: covered by card 11.
  - `tenting/tenting_test.go:131-262`: builds its `Confinement` directly, so it is unaffected.
  - `creelcli/smoke_broker_test.go:364`: builds its own words, so it is unaffected.
- **Card 14, a tented `lym fabric add`, `remove`, `reconcile`, `prune --apply`, `cleanup --apply`, `push`, `sync` and `pull` refuse.**
  - Docs that tell a session to run them:
    - `contracts/stencils/shed/shed-template-driver-guide.md` (`remove`, `reconcile`, `prune --apply`, `cleanup --apply`, `add`): covered by card 14.
    - `contracts/orchrole/role-benches.md:6-7`: "A bench's worktree is made from its task's worktree with `lym fabric add`, and the task's agent runs the bench there." Not covered.
    - `contracts/orchrole/role-beams.md:93` ("Never repair a run with `lym fabric add`"): still true, so it is unaffected.
- **Cards 8, 13 and 14, the merge result travels back to the tented verb.**
  - Card 14 prints a `merged` field "from the host's answer".
  - Producers: card 8's `HostMergeIn` returns `fabriclayout.MergeResult`, and card 13's `runBrokeredFabricMerge` answers `conflicts`, `committed`, `already_up_to_date` and `staged`.
  - Neither produces `merged`. Covered only by the reader, card 14.

**Findings**

1. **MEDIUM, design. Location: `_lym/plan/10-strandbroker-host-kinds.md`.**
   - Summary: the new request fields reach the runner, but card 10 misses two readers of a run request:
     - the live-run facts, `strandbroker/handlerfacts.go:162-168`, which copy only `Kind`, `Worktree`, `Attempt`, `Starter` and `Envelope`;
     - `liveRunToJoin` in `strandbroker/decidestart.go`, which matches a gated start only by kind and target, plus attempt or envelope for the loom kinds.
   - Effect: a second `fabric-merge` start for the same worktree joins any live `fabric-merge` run whatever its step or paths. For example, a `merge --continue` sent while a `merge-stage` run is live gets the stage's result as its own, and the continue never runs.
   - Evidence: `handlerfacts.go:167-168`, `facts.go:47-55`, and `liveRunToJoin` in `decidestart.go` as read in step 1.
2. **MEDIUM, consistency. Location: `_lym/plan/14-fabriccli-in-tent-code-store.md`.**
   - Summary: card 14 prints a `merged` field naming the parent branch, but nothing produces it:
     - card 8's `HostMergeIn` returns `fabriclayout.MergeResult`, which has no such field;
     - card 13's answer lists only `conflicts`, `committed`, `already_up_to_date` and `staged`.
   - Evidence: card 14 lines 49-50; card 13 line 31; card 8 lines 4 and 99; `fabricengine/merge.go:125-129`.
3. **LOW, scope. Location: `contracts/orchrole/role-benches.md`.**
   - Summary: card 14 makes a tented darn writer's bench-pair `lym fabric add` refuse. The orch's role doc still says the bench worktree is made with `lym fabric add` and that the task's agent runs the bench there. No card lists the doc.
   - D10's Bound and the Open risk accept the refusal, so this is a stale-doc gap, not a design gap.
   - Evidence: `contracts/orchrole/role-benches.md:6-7`.

No throwaway repositories were created.

**Tool calls**

1. Grepped the callers of `.MergeTree(` and every reference to the resolvers card 7 moves: the manifest held the merge-tree definitions, not the full caller set.
2. Grepped tests that pin `LYM_TENTED` lines and the callers of `tentConfinement`: the manifest did not cover card 11's exact-line tests.
3. Grepped `contracts/` for the verbs card 14 refuses, and `fabricengine` for the push-child spawn: the manifest held no stencils besides the shed guide.
4. Read the `LYM_TENTED` lines in `tenting_test.go` and `smoke_broker_test.go`, and the env building in `tentConfinement`: to settle whether those tests go through the changed builder.
5. Grepped the push-spawn action and `role-benches.md` / `role-beams.md`: to confirm the orch docs' wording and where the detached push starts.
6. Grepped readers of `RunRequest` and the run-facts fields: the manifest did not cover `handlerfacts.go` or `facts.go`.
