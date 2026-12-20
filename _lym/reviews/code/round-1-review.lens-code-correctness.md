```yaml
lens: code-correctness
outcome: reported
```

The code-correctness lens traced each function and branch the diff adds or changes in `internal/preflight/preflight_integration_test.go`. It found one MEDIUM finding and no wrong results.

**Function or branch, the case run, verdict:**
- `assertCheckResolved`: with a nil `want`, it asserts OK. When `CheckResolved` errors, it calls Fatal and the flow ends. Correct.
- `rename`: a rename that fails calls Fatal before the restore is built, so nothing is half-moved. On the round trip, `.git` and `PrimeRecords` come back at the same path. Correct.
- `writeUntracked`: writes and removes `untracked.txt`. If the remove fails, it calls Fatal. Correct.
- `modifyReadme`: with `stage` false or true, `git checkout HEAD -- README` resets both the index and the worktree. Correct.
- `divergeCodeBranch`: with the prime on `main`, it checks out `code-only`, goes back to `main` and runs `branch -D`. Correct. A detached HEAD would make `CurrentBranch` return `HEAD` and the restore fail, but a healthy fixture's pair has matching branch names, so that state is ruled out.
- `breakJunction`, shape Missing: on both `_lym` and `_extra`, `RawTarget` reads the literal target. Remove runs, `RemoveAll` of an absent path is nil, and the link is recreated. Correct.
- `breakJunction`, shape NotALink: `RemoveAll` deletes the real directory and the link is recreated. Correct.
- `breakJunction`, shape PointsElsewhere: `RemoveAll(link)` takes out the symlink without following it, `RemoveAll(wrongTarget)` takes out the stray directory, and the link is recreated. Correct.
- `breakJunction` when `replace` fails: the link is left missing, but Fatal ends the flow. Correct under the "failed step ends its flow" rule.
- PrimeNameFailure: `.git` is renamed aside. `PrimeName` fails, so `CheckGeometry` short-circuits, and the restore renames it back. Correct.
- DirtyBothSides and DirtyAndBranchDiverged: the composite restores run in reverse order. An untracked file survives the checkout either way. Correct.
- FabricNotReady: `PrimeRecords` is renamed aside, `Ready` is false, `Healthy` is skipped, and the restore renames it back. Correct.
- ConfigLoadFailed: the original bytes are read, corrupted and written back. `configengine` keeps no load cache; the only package-level `sync.Map`s hold warnings (`config.go:326`, `:370`). Correct.
- Failure-row step closure: an assertion mismatch uses `t.Errorf`, so the restore still runs and the step fails. A `CheckResolved` error calls Fatal and skips the restore, and the flow ends. Correct.
- "Reconcile repairs a missing optional junction": the link is removed, `CheckJunction` is reported, Reconcile reports `JunctionRepointed`, the link exists again and the hub reports OK. Correct.
- "ResolveMode refuses a wired worktree's subdirectory": `mode-probe` is new and its `mkdir` succeeds. It returns the gated error, the zero `Mode` and a nil Location. It leaves an empty directory behind, which git does not see. Correct.
- "ResolveMode degrades a hub missing its board `_lym` to standalone": the board `_lym` is renamed aside and the result is standalone. If `ResolveMode` errors, Fatal skips the restore, but the flow ends. Correct.
- `assertLymOwnStateIsExempt`, root hub after the rows: at that point records holds no untracked files, so `git add -A` commits only the halt note. `Clean` is false and `CheckResolved` reports OK. After `plan.md`, it reports `CheckWorktreeClean`, then the file is removed. Correct. For the `backend` hub, the step runs on a fresh hub. Correct.
- "a subpath-anchored hub is not rejected": it runs on a hub that still holds the own-state files and `mode-probe`, and it asserts only that no `CheckGeometry` failure is reported. That claim is unaffected by the leftovers. Correct.
- `TestOutsideAHub` rows: each row runs on its own `t.TempDir()`. The `t` passed to the `cwd` function is the subtest's. Correct.

**Findings**

1. **MEDIUM, design.** Location: `internal/preflight/preflight_integration_test.go:478-485`, the failure-row step closure in `TestHub`.
   - Summary: no step checks the hub is healthy again after a restore. A restore that left drift classified as `CheckJunction` would still let every later row pass, because they all expect `CheckJunction`. That covers the six `BrokenJunction_*` rows after ConfigLoadFailed and the first assertion of the Reconcile step. Those rows would then not check the corruption their names state.
   - The old per-row fresh hubs ruled this out. The first healthy assertion after the rows is the end of the Reconcile step, and Reconcile itself may repair the leftover drift first.
   - The restores I traced are complete and call Fatal on every I/O error, so nothing fails today. The gap is that nothing verifies it.
   - Evidence: `internal/preflight/preflight_integration_test.go:478-485` (`restore(t)` with no assertion after it) and the row order in `failureRows`, ConfigLoadFailed `want: CheckJunction` followed by the `BrokenJunction` rows at lines 288-380.
   - Fix: assert `assertCheckResolved(t, h.Location)` after `restore(t)` in each row step. This costs one extra `CheckResolved` per row.

**Tool calls**
- grep of `internal/configengine/*.go` and `internal/fabricengine/junctionnames.go` for caches: my context did not show whether a config load is cached across `CheckResolved` calls, which decides whether the ConfigLoadFailed restore takes effect.

I created no throwaway repositories.
