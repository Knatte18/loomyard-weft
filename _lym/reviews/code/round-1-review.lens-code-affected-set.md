```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each signature, message, field or behaviour the diff changes, I looked for callers, tests, docs, guard lists and pattern files outside the touched lines that it leaves wrong.

**Per change: the set found, and whether it is covered**

- **Engine helpers the diff deletes, and their stale names.** The removed helpers include `keepingFirstError`, `applyStaleRemoval`, `deleteWarpBranch`, `deleteTaskBranchAtTip`, `deleteWeftBranch(OnRemote)`, `removeStalePair`, `deleteArchivedTaskBranch`, `dropStaleOriginTracking`, `adoptWeftWorktree`, `createDormantWeftForRawWarp`, `deleteAdoptedWeftBranch`, `restoreWeftLockDir`, `setAsideWeftTip`, `removeSibling`, `addBeforeWeftReplaceHook`, `syncOptions` and the `*Steps`/`pruneRun` structs.
  - A repo-wide search over `.go`, `.md` and `.yaml` finds no reference left in code, tests, docs, `pattern/` or `PATTERN.md`.
  - The remaining hits are same-named fields in other packages (`fabriclayout.RemoveResult.SetAsideTag`, battencli `RecordsCommitted`, webstercli `syncOptions`). Covered.
- **fabriccore facts the diff removes, and changed signatures.**
  - Removed fact fields: `CodeWorktreeMade`, `RecordsAdopted`, `RunRecordsTracked`, `RecordsBranchCreated`, `RecordsRootResolved`, and the Removal, Cleanup, RemoteWarp, TeardownSide and TakeoverLand fact fields.
  - Removed fields: `FieldTeardownReports`, `FieldTeardownDeletes` and `FieldTaskBranchDelete`.
  - Changed signature: `PruneEntries(facts)` → `PruneEntries(snapshot)`.
  - The only users are fabriccore's own tests and fabricengine, all updated in the diff. Covered.
- **Error wording changes.** Examples: "replace leftover weft branch", "delete local task branch", "for the takeover of run", "clone warp … (from …)", the rollback log texts, "look up warp branch", "archive weft tip of".
  - No test in `internal/` or `cmd/` outside fabricengine asserts any of them, and no fabricengine test does either.
  - The D8 rule on message wording holds. Covered.
- **`cmd/lym` destructive guard (`destructiveguard_test.go`).** The guard bans destructive tokens by file.
  - The new `runners.go` holds no banned token, since `"worktree", "prune"` is not banned.
  - `pendingteardown.go` is allowlisted, but its reason text names the wrong function now (F1).
- **`cmd/lym/gitrepoboundary_test.go`.** It pins gitrepo methods by name, not by file, so methods that moved into `runners.go` (`DropRemoteTracking`, `MergeFFOnly`, `PushCommit`) need no change. Covered.
- **The destruction gate test (`broadguards_test.go:TestDestructionGate_RefusesOrActsPerCheck`).** It is unchanged and still drives exported verbs such as `Topology.Remove`. Covered.
- **New doc and comment claims.**
  - `doc.go` registry paragraph: F2.
  - `executor.go` file header: F3.
- **`pattern/PATTERN-fabric-core.md`.** The two bullets the diff adds match the registry and produced-fact code. No PATTERN change was declared for this round, so none had to land. Covered.
- **Commit messages.** There are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in the range. Nothing to judge.

**Findings**

- **F1 — LOW, consistency, `cmd/lym/destructiveguard_test.go:109`.**
  - The allowlist reason for `pendingteardown.go` still says "clearPendingTeardown's os.Remove deletes…".
  - The diff moved the `os.Remove` into the new `removePendingRecord`, which the new registry runner `runPendingClear` also reaches (`internal/fabricengine/pendingteardown.go`, diff 010 lines 289–306).
  - The audited call site the reason names is no longer where the call is. D8 allows guard allowlist updates that a moved file forces, so this update is in scope.
- **F2 — LOW, consistency, `internal/fabricengine/doc.go:501`.**
  - The new paragraph says "Every runner of a destructive kind lives in `destroy.go`."
  - But the registry runner `runPendingClear`, which deletes a file through `os.Remove` (a guard-banned token), lives in `pendingteardown.go`.
  - So either the doc claim or the runner's placement is wrong. Diff 010 lines 295–306 and the `runnerRegistry` entry in diff 012 line 41 show it.
- **F3 — NIT, consistency, `internal/fabricengine/executor.go:1–3`.**
  - The changed file header says the file "holds the per-verb runner maps of the verbs that do not run through the runner registry".
  - It holds only the `runnerMap` type and `keepingLastError`. The maps themselves stay in each verb's file (for example `hubpull.go`, `pull.go`, `replay.go`, `bolt.go`), as diff 009 lines 51–53 and 82–84 show.

**Tool calls**

1. A repo-wide grep for the removed identifiers, to find stale references outside the diff that the context lacked.
2. A grep of tests and docs for the changed error texts and the removed fields, to find assertions outside fabric that the context lacked.
3. A grep of `cmd/lym/destructiveguard_test.go` for the guard's file allowlist, which the context lacked.
4. A read of that file's lines 55–110 for the banned tokens and the `pendingteardown.go` reason.
5. A grep of `cmd/lym/gitrepoboundary_test.go`, to see whether its pinning is by file or by method.
6. A grep of `internal/fabricengine/doc.go` for prune, rollback and runner claims beyond the diff hunk.

I created no throwaway repositories.
