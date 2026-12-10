```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function or branch the diff adds or changes with one concrete input.

**Per function or branch: the case I ran, and the result**
- `fabricengine.isMainWorktree` / `ConfigDirs`
  - `.git` directory (main worktree): Prime true. Correct.
  - `.git` file pointing to `worktrees/x` with a `commondir` file (beam or task): Prime false. Correct.
  - `.git` that does not read: Prime false. Correct.
  - No Bolt checkout: Prime is left unset. Correct.
- `configengine.LayerFile` worktree case, with Board set:
  - Prime and per-worktree module: no file. Correct.
  - Prime and no Board: anchor file. Correct.
  - Hub-wide module: no file, as before. Correct.
- `configcli.selectedLayer`
  - Prime, no `--layer`, per-worktree module: default layer. Correct.
  - Prime with `--layer worktree`: refused, naming `--layer default`. Correct.
  - Hub-wide module with no board: the first case wins, worktree layer. Correct.
- `configcli.setHubWide` without `refuseDefaultDeniedSet`, prime running `--set autonomy=maybe`: the write goes through. **Wrong**, finding 1.
- `dobbyengine.TaskSettingPlace.ownDirs` / `fileTaskSetting`
  - Board "": `Dirs{Anchor}`, the worktree file. Correct.
  - Prime place: the Bolt file plus the local file, and a worktree file in the anchor is ignored. Correct.
- `hubgeom.OwnSettingDirs`
  - Beam: `{Anchor}`. Correct.
  - Prime: `{Anchor, Board, Prime}`. Correct.
- `hubgeom.namedAccountLetters` reading the prime through `OwnSettingDirs`: Bolt `account: 2` is read. Correct.
  - The error text names `place.Anchor`, which is still the prime anchor. Correct.
- `hubgeom.readMaxRuns` with Bolt `max_runs: 5`: the prime gets SetBy root, and a beam gets empty SetBy. Correct.
- `planPrimeFold`
  - Clean present file: folded. Correct.
  - Present and uncommitted: held. Correct.
  - Absent and uncommitted: commit only. Correct.
  - Mid-merge: an empty plan. Correct.
- `foldPrimeConfig`
  - The stat of a file fails with something other than absence: error. Correct.
  - Mid-merge: no fold and `deferred` false; the prime's worktree step marks the walk stale. Correct.
  - The second of two files fails after the first was removed: the error reaches the Write closure, `primeBefore` was taken first, and the restore puts both files back. Correct.
  - Beam file holding account `3`, letter C missing from the committed list: `renamePrimeBeamValues` holds the number, ignores `held`, and the fold moves the number into Bolt. **Wrong**, finding 2.
- `foldPrimeFile`
  - Board file absent: `Merge(nil, upper)` gives `upper`. Correct.
  - Prime file comment-only beside a present board file: lower is returned, unchanged, and the prime file is removed. Correct.
  - Both files empty: the board file is written with the sparse header. Correct.
  - `Merge` uses the same `OpenMaps` and `WholeEntries` as `configengine`'s stacking (`layers.go:690`), so the folded Bolt file resolves to what the prime ran on. Correct.
  - Prime or board file does not parse: the error is a plain `fmt` error. **Misreported way forward**, finding 3.
  - `os.Remove` of the prime file fails after the board write: error, and both files are restored. Correct.
- `reconcileHubWide`
  - Board commit fails: `primeBefore` is restored, then `prior`. Correct.
  - Write skipped: `primeBefore` is empty, so the restore does nothing. Correct.
  - Commit succeeds and `commitPrimeFold` fails: `foldDeferred` is set and the stamp stays stale. Correct.
  - Folded board bytes unchanged: the file is not in `written`, and the prime removal is still committed. Correct.
- `commitPrimeFold`
  - Empty list: nil. Correct.
  - Rejected before commit: the files are unstaged and an error is returned. Correct.
  - `res.Committed()` with a later error: the error is returned and the walk logs "removed but not committed", which is false. Finding 4.
- Stamp gating with a prime file that comes back through git after the walk stamped the build: every load ignores the file (Prime gives no worktree layer), and nothing folds it until the next build. Finding 5.

**Findings**

1. **BLOCKING, design**, `internal/configcli/hubwide.go:427–440` (`setHubWide`) together with `internal/dobbyengine/config.go:313–316`.
   - In the prime, `lym config beam --set autonomy=maybe` now writes the Bolt file, and nothing checks the per-task value. `validateHubFile` does a strict load of the template's types. `checkModuleWrite` runs `LoadConfig` with `Dirs{Board}`, and its per-task check loop skips any value whose origin is `LayerDefault`.
   - Before the change, the same command wrote the prime's worktree file. That origin is checked, so the write was refused.
   - Now the invalid value is committed to P0's file. It then breaks every task's lookup across the hub, since `fileTaskSetting` refuses it at read time.
   - The skip of `LayerDefault` rested on the Bolt file deciding no per-task value. The diff reverses that, and the `dobbyengine` doc lines it deleted described this exact skip.

2. **MEDIUM, design**, `internal/hubreconcile/primefold.go:614–624` (`renamePrimeBeamValues`).
   - The `held` result of `RenameWorktreeValues` is dropped. A prime account number whose letter the committed list lacks, or any number while `claude.yaml` is uncommitted, folds into the Bolt `beam.yaml` as a number.
   - `addRenamedAccountLetters` → `dobbyengine.RenamedAccountLetters` scans only the worktrees' own files (`accountrename.go:105`). It never sees the number, so the letter is never added and the number is never renamed.
   - The walk does not leave the stamp stale for it either.
   - The old prime path added the letter to the list and renamed the number on a later walk. The rewritten test (`accountletters_integration_test.go:84`) moved that case from the prime to the pair, so no test covers the loss.

3. **MEDIUM, design**, `internal/hubreconcile/primefold.go:164–170` (`foldPrimeFile`).
   - When the prime or board file does not parse, the error is not a `configsync.FileError`. `boardErrorFor` therefore renders `WorktreeError` with no File, and its way forward reads "re-run this command" (`hubreconcile.go:106`). The failure repeats on every walk.
   - `Ensure` fails `lym beam start`, `lym batten run` / wire and adopt check.
   - In the prime, the operator cannot reach the prime's file through `lym config`: `--layer worktree` is refused. Before the change, a broken prime file failed the worktree step with a `FileError` that named the file and the module.

4. **LOW, design**, `internal/hubreconcile/primefold.go:674–676` and `walk.go:330–333`.
   - When the commit lands but `Fabric.Commit` returns an error afterwards, `commitPrimeFold` returns that error. The walk then logs "the prime's folded config files are removed but not committed", which is false in that case.

5. **LOW, design**, `internal/fabricengine/junctionnames.go:56` and `hubreconcile` stamp gating (`walk.go:87`).
   - A prime config file that reappears after this build stamped the hub is ignored by every load and is never folded until the next binary changes the stamp. Examples: a commit pulled from a machine on an older build, or a checkout of an older commit.
   - Nothing warns about it: its values silently decide nothing.

I created no throwaway repositories.

Tool calls:
1. `grep` of the `yamlengine.Merge` callers, `ownTaskSetting`, `addRenamedAccountLetters` and `accountLettersForRename`. My context lacked `configengine`'s stacking merge arguments and whether the letter step scans the Bolt `beam.yaml`.
