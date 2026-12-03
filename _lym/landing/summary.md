# fabric: one runner per action kind, adopted by a first set of verbs

Several fabric verbs ran the same `fabriccore` action kind through runners of their own,
each reading and writing that verb's private state.
`internal/fabricengine/runners.go` now holds a registry with one runner per action kind,
so verbs that list the same kind share its runner.

The verbs on the registry are add, clone, checkout, remove, prune, reconcile, both cleanup sweeps, takeover,
task branch discard, the teardown of ended pairs, the pending-teardown settle, the teardown child and the owed tag pushes.
Their per-verb runner maps and the state those runners kept are gone.
The other verbs still hand `runRule` a runner map of their own, now typed `runnerMap`.

The git commands a verb runs, their order and their count may differ, and so may error wording.
The following are meant to be unchanged:

- the refs, worktrees, tags, junctions and files a successful verb leaves;
- which refusals a verb makes and when, by class, each still naming its way forward;
- the error types and sentinels callers outside fabric test with `errors.As` or `errors.Is`;
- the locks a verb takes, the remote-refs lock included;
- the mutation record's entries, kind for kind;
- the archive tag before every teardown of a records branch, the push order of `PATTERN-pair-remote`
  and the housekeeping of `PATTERN-fabric-boundary`.

The names and signatures of the exported `internal/fabricengine` verbs, handles and types
that packages outside fabric call stay source-compatible.
Outside `internal/fabriccore`, `internal/fabricengine` and `pattern/`,
the only file changed is `cmd/lym/destructiveguard_test.go`.

## Design

- **Actions carry every input.**
  A runner reads only its action's fields and the shared `runEnv`.
  Where two verbs need one kind to behave differently, the core sets a field on the action:
  `Owner`, `Dirt`, `Force`, `Fallback`, `Undo`, `Local`, `Unrecorded` and the like in `internal/fabriccore/action.go`.
- **Produced facts come back on the outcome.**
  `Outcome` gains `Err` and `Produced`, with the fields each kind sets declared in `fabriccore`.
  Rules, inverse actions and results read them there instead of from snapshot fields filled by a later read.
  `PruneEntries` accordingly takes the snapshot.
- **Rules list steps that runners used to do on their own.**
  Prune clears one stale pair per action list.
  Removal lists the registration prunes, the removal of a refilled task directory and the task branch delete as actions.
  A failed records prune, a refilled directory that cannot be deleted or a kept task branch does not end a removal.
- **Ownership tokens live in the engine.**
  `createdTokens`, beside `Mutations`, keeps the proof of each path and branch a run creates, keyed by that creation.
  An inverse action declares `OwnedCreated`, and its runner presents the token to the destruction gate.
- **Some gate declarations come from the action.**
  For a ref delete, a hub teardown and a worktree removal without a `Slug`,
  `destroy.go` maps `Owner` and `Dirt` to the gate's ownership and dirtiness declarations,
  and a missing one becomes the zero declaration, which the gate refuses.
  Other destructive runners, a pair's worktree teardown among them, do not take their declarations from these two fields.
- **Destructive runners live in `destroy.go`.**
  That covers every runner that removes a worktree, a branch or operator content.
  Runners that drop only bookkeeping, such as a remote-tracking ref of a branch origin lacks
  or fabric's pending-teardown record, may stay with their concern.
  `TestDestructionGate_RefusesOrActsPerCheck` in `internal/fabricengine/broadguards_test.go`, unchanged here,
  drives exported verbs into gate refusals at containment, ownership and dirtiness.
  Its removal rows hold that an untracked file refuses an unforced removal, that force takes the pair down,
  and that force does not remove a worktree the repository does not register as the pair's.

`PATTERN-fabric-core` and both packages' `doc.go` state the registry rules.
The destructive guard's allowlist reason for `pendingteardown.go` in `cmd/lym` names the new delete function.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
