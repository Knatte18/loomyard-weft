```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes through one concrete case.

**Per-function list**
- `landedPairHub.Build` (fabriccli `hubtemplates_integration_test.go:308-316`). Case: the template built with the base pair `landed`, which `AddPair` pushes with explicit `SyncOptions{}`, so `FABRIC_SKIP_PUSH` at build time has no effect. The held commit lands on the records sibling and the trailer-carrying landing commit lands on the prime, both unpushed. The board is untouched, so `requireBoardAtUpstreamTip` passes. Correct.
- `copyLandedPairHub` (`removelanding_integration_test.go:362-373`). Case: a fresh copy. `held` is the records sibling's HEAD and `tip` is the prime's HEAD; both are the Build's commits because Build makes no later commit and the copy touches only the board. On a failed copy or rev-parse, the hubforge and gitkit helpers fatal. Correct.
- `seedLandedEntry` (`:375-392`). Case: status `"running · Finalize"`, then `StatusDone`. A `LoadConfig`, `UpsertTask` or `SetStatus` failure fatals with the slug named. The status pointer is taken from a local. Correct.
- `requireRemoveRefused` (`:409-468`). Case: the owed landing with the ledger, then without it. Each flag set (nil, `--force`, `--remote`) must exit non-zero with the pusher message. The pair must stand, origin refs must be unchanged and the entry must not be done. The `board` handle passed in reads the same `BoardDir` the verb writes. Correct.
- `RemoveScenario` gone-pending step on `owedHub`. Case: slug `gone-pending` in a hub that also holds `landed`. The steps and mutations assertions are scoped to that slug's record and lock, so the extra pair cannot change them. Correct.
- Owed-landing subtest on the same copy. Case: it starts after the gone-pending step left only a teardown lock for another slug. That is the same order and residue as on the old shared hub. Correct.
- Dropped-landing rows (nil and `--remote`), each on its own copy. Case: `KeepHeldRecords` plus a `Dropped` entry keyed `landed` with tip equal to the prime HEAD. The three post-conditions are read on that copy's `RecordsBare`, records root and ledger. Correct.
- Pushes-off rows. Case: `t.Setenv` inside a subtest of a non-parallel test is legal. `pairteardown.New` is built on each copy's own `Location`. `RemovePair` with Force on the landed pair, its entry done and no ledger entry. Correct.
- `newAnchorPairHub` (`anchor_integration_test.go:43-55`). Case: the cleanup order is RLock, TempDir (inside `CopyHub`), sink reset, then commit. They run LIFO: sink reset first, then TempDir removal, then RUnlock. That is the order `newAnchorCLIHub` and `trackSubOnPrime` give. Correct.
- Killed-move step on its own copy. Case: weft-only setup of the move record, the staged and unstaged moves and the file written after the kill. It does not depend on where `sub/` is tracked on the warp. Refusal, then resume. Correct.
- Mover step. Case: the pair's warp tracks `sub/`, unpushed. The print, move, links, re-print and no-op calls all go through slug `pair`. The records-sibling refusal is unchanged. Correct; the after run passed on this tree.
- Child step. Case: `AddPairWith(child, Parent: "pair")`. `resolveAddParent` forks from the parent's local HEAD (`addparent.go:49-68`), so the child carries the `sub/.keep` commit, and pushing the child pushes it. The child keeps anchor `.`; the merge into `pair/sub` brings `child-only.txt` across, and the marker stays `sub`. Correct.
- `PushAndUnwireATaskPair` on its own copy. Case: the template pair has already been pushed. The new commits on both sides are unpushed. `warpBranch` is read from the checkout before the push, so it does not assume branch name equals slug. Plain `push` and `unwire` set no trace sink: only the bypass push, the teardown child and anchor's `ReopenLog` do (`weft_verbs.go:279`, `teardownchild.go:73`, `anchordeps.go:318`). So the step's TempDir removal cannot race a sink. Correct.
- Merge target step on its own copy. Case: the pair is forked before the source branches are seeded on the copy's prime, the same order as before. It no longer inherits the earlier steps' webster `state.json`. Its assertions check only `committed`, the exact error string and unchanged HEADs, so they do not depend on that warning. Correct.
- `TestInstallRequiredSeams` with slug `pair`. Case: `isReserved("pair")` is false and `NamedWorktree("pair")` resolves on the copied shape. Correct.
- battencli catch-up, lost refspecs. Case: the copy is taken before `BOARD_SKIP_GIT`, which hubforge's own git calls ignore. `AddPairWith(alpha, SkipPush)` then runs under the variable, as before. Correct.
- battencli catch-up read, lost refspecs. Case: the copy, then the rename to `-unread`. The rename-back cleanup is registered after the copy's TempDir, so it runs before the removal. The process's layout cache has never seen the renamed path. Correct.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. Grepped `FABRIC_SKIP_PUSH` in fabricengine and hubforge, and read `boardkit.InstallReplay`. My context lacked whether the template build's pair push or Bolt replay depends on process env or on which test builds the template first. It depends on neither: `AddPair` passes explicit options, and the replayers register once per process.
