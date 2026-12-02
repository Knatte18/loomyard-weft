```yaml
lens: code-scope
outcome: reported
```

**Lens: code-scope.** I traced each diff change to the goal points of the decision record's `## Goal`. The record has no `Added after Discussion` entries.

Goal points:
- **G1:** the reader holds one read per field, reads it once a phase, again on `Reread`, and again under a later phase's lock.
- **G2:** ref, `HEAD`, upstream, branch and worktree-list reads run in process, falling back to git when `extensions.refStorage` is not `files`.
- **G3:** a new gitrepo typed read of the repository-local `remote.*` and `branch.*` keys.
- **G4:** a typed read of `git rev-parse --git-path hooks`.
- **G5:** `gitrepo.New` is called in the reader for the verbs it serves, and the reader holds the handles their lock callbacks use.
- **G6:** the listed verbs pass the reader to `runRule` and lose their own read closures.
- **G7:** D8 and D9 bound the change.
- **Exports:** the reader type, its field registry and its handle accessors.

**Changes and what they trace to**
- `executor.go`: the `fieldReader` interface, the `snapshotRead` adapter and `reader.begin`/`read`/`reread` → G1.
- `snapshotread.go`: the registry, `cursorField`, `publishing`, the per-phase `done` map, `repo()`, `filesRefStorage`, `branchTip`, `localRefs` and the hub-wide reads moved into methods → G1, G2 (in part), G5 (in part), Exports.
- `snapshotread.go` `branchExists` → none. Nothing calls it (see F1).
- Reader moves:
  - add, checkout, clone, cleanup, the cleanup remote warp, prune, remove, remote teardown, takeover, takeover landing, task-branch discard, reconcile, origin judge and ended-run teardowns → G6.
  - `ReadDetachState` → G6 (detach).
  - `SettleGonePairTeardown` (`pendingteardown.go`) → G6, as part of remove's teardown family: it returns `RemoveResult`, and its callers are fabriccli's remove path (`fabriccli/fabric.go:1044`) and batten's cancel.
- The other verbs wrapped in `snapshotRead(...)` (anchorchange, bolt, codetipsettle, commit, handover, hubpull, merge, mergelifecycle, pairbranch, parenttips, pull, pushanchored, pushclassified, replay) → forced by the `runRule` signature change.
- `requiredseams.go` now calls `readSeams` → forced by the reader rewrite.
- `originreconcile.go`: the lock callback takes the remote-refs locks through `reader.repo(dir).HoldRemoteRefs()` → G5.
- `gitrepo/remote.go` `LocalConfig`, its test, and the switch of `recordsgit.go:219` and `recordsreads.go:231` to it → G3.
- `takeoverwrite.go` `signalLockWait`, plus `TestTeardownLock_TakeOverMovesOntoTheTipPushedWhileItWaited` and the `broadlocks_test.go` header → test seam and test for D2's lock-interleaving acceptance criterion; forced.
- `doc.go` reader paragraph → forced by the reader rewrite.

**Decisions and the changes that build them**
- **G1:** built.
- **G2:** partly built. The reader's `branchTip` and `localRefs` have the fallback, and only cleanup and task-branch discard use `branchTip`. The moved verbs' other branch, `HEAD` and upstream reads stay outside the reader (F2).
- **G3:** built.
- **G4:** no new read; the existing `gitrepo.Repo.HooksDir` (`refscan.go:257-258`) already runs `rev-parse --git-path hooks`, so the goal's outcome holds. No finding.
- **G5:** partly built. Many moved verbs still open `gitrepo.New` directly in their read paths (F3).
- **G6:** built.
- **G7:** no exported signature changed, and nothing outside fabric changed.
- **Exports:** built, package-internal.

**Findings**

F1. Severity BLOCKING, class scope.
- **Location:** `internal/fabricengine/snapshotread.go`, `branchExists`.
- **Summary:** `(*snapshotReader).branchExists` has no caller anywhere. It traces to no use, and PATTERN-test-only-code requires every non-test function to be reachable from a `main` package.
- **Evidence:** the definition is at snapshotread.go diff lines 332-337. A grep for `.branchExists(` over `internal/` matches only that definition; the hit at `snapshotread.go:214` is its own body.

F2. Severity MEDIUM, class scope.
- **Location:** `internal/fabricengine/remove.go:447`, `remoteteardown.go:301`.
- **Summary:** G2 asks for in-process branch reads in the moved verbs. Remove and remote teardown, both moved onto the reader, still read branch tips through `localBranchTip`, which runs `git for-each-ref` via `RefObject` (`archive.go:140`), not through the reader's `branchTip`.
- **More:** the moved verbs' existence checks also bypass the reader, through `weftBranchExists` (`remove.go:311`, `648`; `add.go:419`) and go-git `BranchExists` (`add.go:415`, `checkout.go:109`, `cleanup.go:324`, `remove.go:681`, `902`). The go-git ones have no refStorage fallback.
- **Evidence:** the grep output for `localBranchTip`, `weftBranchExists` and `gitrepo.New(` in the moved verb files.

F3. Severity MEDIUM, class scope.
- **Location:** `internal/fabricengine/add.go:415`, `checkout.go:109,116`, `cleanup.go:106,324,346`, `remove.go:432,442,681`, `reconcile.go:258,452`, `cleanupremotewarp.go:98,349`.
- **Summary:** G5 asks that `gitrepo.New` be called in the reader for the verbs it serves. These verbs' field reads still open their own handles: `RemoteURL`, `BranchExists`, `RefSHA`, `HeadRef`, `BranchCheckouts`. Only cleanup's orphan read, remote teardown's local side, the takeover's fetch and landing, task-branch discard, `ReadDetachState` and origin judge's lock callback use `reader.repo`.
- **Evidence:** the same grep output.

Tool calls:
1. One grep of `gitrepo.New(` in the moved verb files, callers of `SettleGonePairTeardown`, and the remaining `localBranchTip`, `weftBranchExists` and `ForEachRef` uses. My context held only the diff's hunks, not the untouched read paths of those files or the settle verb's callers.

I created no throwaway repository.
