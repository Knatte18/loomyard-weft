# Card 11 — fabric-lock-backstop

**Create:**
- `plan:internal/fabriccli#queueBackstop` -> `func queueBackstop(location *lymcwd.Location, boltDir, branch string) error`
- `plan:internal/fabriccli#AcquireBranchLockForTest` -> `func AcquireBranchLockForTest(ctx context.Context, location *lymcwd.Location, boltDir, verb string) (func(), error)`
- `internal/fabriccli/anchorqueue_integration_test.go`
- `plan:internal/fabriccli_test#TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes` -> `func TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes(t *testing.T)`
- `internal/runpusher/newdeps_conditions_integration_test.go`
- `plan:internal/runpusher_test#TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush` -> `func TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush(t *testing.T)`

**Edit:**
- `internal/fabriccli#acquireBranchLock`

**Delete:**
- `internal/runpusher#TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush`

**Extends:**
- `internal/fabriccli/doc.go`

**Uses:**
- `internal/fabriccli#runHubPull`
- `internal/landingqueue#Store.Backstop`
- `internal/runpusher#ParentTarget`

**Intent:** Run D6's backstop at the fabric verbs' taking of the parent lock, so a move a dead leader made gets its ledger landings before anything else acts on the parent.

`acquireBranchLock` is the one place `lym fabric anchor` (through `AcquireParentLock`) and `lym fabric pull --hub` (through `runHubPull`'s pair lock) take the parent lock, so one call there covers both.
Right after `store.Acquire` it calls `queueBackstop(location, boltDir, branch)`.
An error releases the lock and is returned, naming the mark file and the cause, with the way forward "clear the cause the error names, then run the verb again, which writes the mark's landings before it acts": a ledger write or ref read that fails keeps the mark, since dropping it would lose the landings the parent owes.
`queueBackstop` builds `landingqueue.Store{Dir: landingqueue.Dir(boltDir), Branch: branch}` and runs `Backstop` with seams over the pair at `location`: `ParentHolds` as `IsAncestor(commit, "refs/heads/"+branch)`, `UpstreamLacks` as the negation against the branch's upstream ref, reading the upstream state as fabricengine's `localBranch.lacks` does, so a branch with no upstream configured lacks every commit, one whose tracking ref a fetch pruned lacks none, and neither returns the ref read's error, and `WriteLanding` as `runpusher.RecordLanding` on `runpusher.ParentTarget(prime, location)` with a `pushledger.Landing` of the slug, tip, records commit, branch and the time now.
`WriteLanding` is a no-op when `fabricengine.EnvSyncOptions().SkipPush` holds, since a hub with pushes skipped records no landing, as Finalize's own backstop does there.
A queue with no mark returns at once.
The fabric verb takes no queue entry and prunes none, since only a run's Finalize prunes, after its own backstop.
`internal/fabriccli/doc.go` gains a sentence that the verbs taking a parent lock write the ledger landings a standing landing-queue mark owes first.

Import cycles.
`fabriccli` now imports `runpusher`, and `hubforge` imports `fabriccli`, so no test in `package runpusher` or `package fabriccli` may import `hubforge`.
`TestNewDeps_ConditionsStopOnAHandOverMarkOrARefusedPush` moves unchanged, its `runpusher` identifiers qualified, from `newdeps_integration_test.go` to `newdeps_conditions_integration_test.go`, tier1 in `package runpusher_test`, so that `newdeps_integration_test.go` drops its `hubforge` import.
`AcquireBranchLockForTest`, written in `export_test.go`, exposes `acquireBranchLock` to the external test below.

`TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes`, tier1 in `package fabriccli_test`'s `anchorqueue_integration_test.go`, over a `hubforge` hub whose parent pair holds two landing commits origin lacks and a standing mark naming them, rows: taking the lock writes one ledger landing per commit with its mark's records commit and removes the mark; a mark whose commits the parent does not hold is removed with no landing written; a parent with no upstream configured writes the mark's landings and removes the mark; with pushes skipped the mark is removed with no landing written; a push ledger made unwritable through `permkit.Chmod` returns the error naming the mark, keeps the mark and leaves the lock free.

**ImpactSummary:** One function whose two callers (anchor and hub pull) both gain the backstop, plus one doc sentence and one test seam; one runpusher test moves to the external package to keep the test binaries free of an import cycle.
