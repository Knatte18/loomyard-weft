```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already write or read what each decision changes, to see whether each decision's result survives them.

**Findings**

1. **BLOCKING — D4 and D3 (destruction chokepoint).** If D4 moves the destructive git calls into `internal/gitrepo` typed methods, the guard that holds the chokepoint stops seeing them, and the record does not say so.
   - `cmd/lym/destructiveguard_test.go` scans only `internal/fabricengine`, and only for raw substring tokens: `"worktree", "remove"`, `"branch", "-D"`, `code.ResetHard(`, `records.ResetHard(`, `RemoveAll(`, `os.Remove(` and the others.
   - It enforces PATTERN-fabric-boundary's rule that `destroy.go` is the only file allowed a destructive primitive.
   - D4 says "no engine file calls `gitexec` directly", with every git call going through typed `gitrepo` methods. Once worktree remove, `branch -D`, remote delete and reset are `gitrepo` methods, any shared runner outside `destroy.go` could call them and the guard would pass.
   - D3's "destructive kinds run through `destroy.go`'s gate" then rests on review alone.
   - Fix: keep the destructive git calls inside `destroy.go` as a named exception to D4, or extend the guard's tokens and scope to the new `gitrepo` destructive methods. Either way, list the PATTERN-fabric-boundary consequence.
   - Survives: `TestMutationRecord_FabricengineProductionSource` in the same file checks that `destroy.go`'s executors take `rec *Mutations`. D3 keeps those executors.

2. **MEDIUM — D4 against error classification.** `outcomeClassOf` in `internal/fabricengine/executor.go` calls `gitexec.IsTransportFailure`. D5's seed-push rule needs the engine to inspect `GitError` and reduce it to facts.
   - PATTERN-fabric-core says "the engine alone maps an error to its class".
   - D4's blanket "no engine file calls `gitexec`" breaks both paths, and the record is silent about it.
   - Fix: bound D4 to running git and parsing its output, and allow the engine to inspect `gitexec` error types. The alternative is for `gitrepo` to export the classifiers.

3. **MEDIUM — D4 against housekeeping.** `internal/fabricengine/housekeeping.go` runs `gitexec.Run` for `config gc.*` and `maintenance.*` (line ~51) and for `gc --auto` (line ~106).
   - PATTERN-fabric-boundary's Store housekeeping rule says only `housekeeping.go` runs `gc` or writes those keys.
   - Moving the calls into `gitrepo` breaks that rule. `## PATTERN changes` does not list PATTERN-fabric-boundary.
   - Fix: keep `housekeeping.go`'s git calls as an exception, or declare the PATTERN-fabric-boundary change.

4. **MEDIUM — D2 and D4 against exported reads that are not verb runs.** About 40 engine files that call `gitexec` contain no `runRule` call.
   - Examples: `status.go`, `worktreelist.go`, `landing.go`, `recordsreads.go`, `pusherreads.go`, `originjudge.go`, `reflog.go`, `hook.go`, `clone.go` (where `CloneHub` is called directly by `fabriccli`), `snapshotread.go` and `configchanges.go`.
   - Packages outside fabric call many of these reads directly, such as the run listing's `taskBranchOnOrigin` and `codeTip` family that `fabric-branch-and-handle` names.
   - D4 says "`gitrepo.New` is called only in the reader and the runner registry", but these paths have no per-run reader. Either they are forced into one the record never describes, or they stay as they are, which breaks D4's review criterion and part of D1's line estimate.
   - The record should say whether exported non-verb reads, and `CloneHub`, are in D2 and D4's scope, and how they get a handle.
   - This also meets `fabric-branch-and-handle`, which plans to pass a handle from `NewRunListing` into those reads.

5. **MEDIUM — D2 (read once) against phases.** The core's phases are `PhasePreLock`, `PhaseUnderLock` and `PhaseOrigin` (`internal/fabriccore/snapshot.go`). Today `runRule` reads the fields each phase names after taking that phase's lock.
   - D2 reads a field "at most once per run", re-reading only on `Reread`. A field read before the lock for an early refusal would keep its pre-lock value under the lock.
   - The under-lock verdict would then act on state that another process may have moved in between: another verb, the background pusher, or a detached teardown child (`spawn.go`).
   - D2 cites the phases as unchanged but does not reconcile the two.
   - Fix: invalidate cached mutable fields when a lock is taken, or re-read under the lock every field the under-lock phase names.

6. **LOW — D2's second-fetch bound.** The bound uses "names that side's tracking ref in `Reread`", but `Reread` names `fabriccore.Field` values, not refs.
   - Existing `Reread` users are `pairpush.go` (`FieldRecordsLanding`, inside a backoff loop), `cleanup.go`, `teardownchild.go` (`FieldTeardownDeletes`) and `takeover.go` (`FieldTakeoverPush`).
   - Whether these re-read origin by fetch or by `ls-remote` decides whether the bound lets pairpush's retry loop see a moved origin.
   - Fix: phrase the bound in fields, and name which fields trigger a fetch.

**Paths traced, per decision**
- **D3:**
  - `destroy.go` executors and the mutation-record guard: survive.
  - The chokepoint token guard under D4: breaks (finding 1).
- **D4:**
  - `executor.go` `outcomeClassOf`: breaks (finding 2).
  - `housekeeping.go` gc and config: breaks (finding 3).
  - Non-`runRule` exported reads, and `CloneHub`: unaddressed (finding 4).
  - Seed-push `GitError` inspection: breaks (finding 2).
- **D2:**
  - Phase locks in `runRule`: break under read-once (finding 5).
  - `Reread` users (`pairpush`, `cleanup`, `teardownchild`, `takeover`): survive, with an ambiguous fetch bound (finding 6).
  - `dotgit`'s refusal of non-`files` ref storage: survives, since the Constraints keep the fallback.
- **D9:** the exported reads that `fabric-branch-and-handle` uses survive in signature, but meet D4 (finding 4).
- **D7:** `builderbudget_test.go`'s cap survives.

**Tool calls**
- Grepped `gitexec.` per engine file, and in `executor.go` and `housekeeping.go`: my context lacked which files call `gitexec` outside `runRule`.
- Grepped for the destructive guard test: my context lacked where the chokepoint is enforced.
- Read the header and token list of `cmd/lym/destructiveguard_test.go`: needed the guard's scan scope and tokens.
- Grepped the core's phase and `Reread` definitions and the detached-spawn files: needed the phase model for D2.
- Read the `Reread` users and `executor.go` lines 60–130: needed how `runRule` reads per phase.
