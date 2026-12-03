```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete input through it.

**Cases run**
- `legacyAccountRename`:
  - int `3` → `"3"`, `C`, renamed. Correct.
  - text `"26"` → `Z`. Correct.
  - `"default"` → `auto` with no letter. Correct.
  - `27`, `0`, `-1`, `"03"` → not renamed. Correct, and it matches what `checkTaskSetting` takes (`internal/dobbyengine/config.go:325-336`).
  - nil, bool, float → not renamed. Correct.
- `RenameEntryAccount`:
  - `"2"` with list `[A]` → held, value kept. Correct.
  - `"2"` with no list → `B`. Correct.
  - `""` → passed over. Correct.
- `RenameWorktreeValues`:
  - `account: 3` with list `[A]` → held=true and no pairs, returns `nil, true, nil`. Correct.
  - `account: 3, task_account: default` with no list → two pairs, one `Set`. Correct.
  - `Set` fails → `nil, false, err`, and the caller restores the snapshot. Correct.
- `RenamedAccountLetters`:
  - The board does not read → error. Correct.
  - A worktree whose `layerValues` fails → skipped. Its rename fails on the same read, so the walk still errors. Correct.
  - `ReadTasks` uses `ListTasksFull`, the same store the carry walks. Consistent.
- `hubAccountLetters`:
  - Unset, or `account_letters:` null → nil, meaning no list. Correct.
  - `[]` → empty, meaning no list. This matches `newLetterMap`, which reads `len==0` as no list. Correct.
  - Scalar `A` or `[1]` → refused with a way forward. That is a hard walk error (see finding 3).
- `addRenamedAccountLetters`:
  - List `[A]` with renames `[B, C]` → writes `[A, B, C]` sparse into the default layer, returns the board-relative file and one line. Correct.
  - `Set` fails → error. `failRestoringConfig` restores the snapshot, which covers the board's config dir. Correct.
  - No list → no write. Correct.
- `reconcileHubWide`, letters step: runs after `moveBeamDefaultsToPrime`, so a value moved into the prime's `beam.yaml` is counted. The letter lines join the notices, which are mailed only after the commit. Correct.
- `carryMovedRunSettings`:
  - Entry with only `account: "2"` and no list → renamed to `B`, line emitted. Correct.
  - Entry held → `held` is true, the function returns true, and the walk counts as skipped. Correct.
  - Entry with run_settings and an account already a letter → only the run_settings change. Correct.
  - Its `hubAccountLetters` error branch is unreachable in practice: the hub-wide step reads the same file first and fails the walk. Harmless.
- `RewriteEntrySettings`:
  - Entry with only an account → visited.
  - A rewrite error → the whole write fails, as before.
  - `afterSave` fails → `board.json` is restored.
  - Correct.
- `reconcileWorktree`:
  - Held with no files → returns `held` (skipped). Correct.
  - Held with other files → commits them and returns held. Correct.
  - `hubAccountLetters` fails → restores and returns an error. Correct mechanically, but see finding 3.
  - Hub-wide step skipped because the board is dirty → reads the uncommitted working-tree list. **Wrong** (finding 1).
- `walkHub`/`ensure`: a held rename makes the walk skipped, so the stamp stays stale. The next walk widens the list and the walk converges. Mail is not repeated, because a held carry yields no lines and `default` is renamed only once. Correct.

**Findings**

1. **MEDIUM**, design, `internal/hubreconcile/walk.go:434-439`.
   - **What:** `reconcileWorktree` reads the letter list from the board's working-tree `claude.yaml`, not from the committed list. A worktree's `beam.yaml` can therefore be renamed to a letter the committed list lacks.
   - **How:** an operator hand-edits `claude.yaml` to add `C` and leaves it uncommitted. `Bolt.Pull` and `PullThenCommitWritten` skip a dirty Bolt (`internal/fabricengine/bolt.go:206-209,243-244`), so the hub-wide step is skipped. `reconcileWorktree` still runs for the prime and every pair, sees `C` in the working file, and commits `account: C`.
   - **Effect:** another machine reads the committed list without `C`. It refuses a value written as a letter (`claudeengine/accountletters.go:177-180`, `readChoice`), but it would have accepted the legacy `3`.
   - **Against the record:** this breaks the decision record's "a rename whose letter the committed list still lacks ... waits for a later walk".
   - **Fix:** read the list as committed, from `HEAD` of the board, in `reconcileWorktree`. Alternatively, pass the hub-wide step's outcome down and hold every legacy-number rename while that step is skipped.

2. **LOW**, design, `internal/hubreconcile/walk.go:313-326` with `walk.go:461`.
   - **What:** the widened list is committed to the board but pushed only by the detached `spawnBoardSync`, which the walk never waits on. The worktree renames to that letter then commit and go out through the code branch's own pusher.
   - **Effect:** if the board push is refused or lags, another machine can see a worktree holding `C` while its board list lacks `C`, and refuse it.
   - **Against the record:** the text says "committed", which this meets, so it is no violation; the cross-machine guarantee rests on board push order.
   - **Fix:** a note in the walk's doc is enough unless the parent wants pushed-before-rename.

3. **LOW**, design, `internal/hubreconcile/accountletters.go:40-60` with `walk.go:295-298,434-437`.
   - **What:** a `claude.account_letters` set to something other than a list of text, such as the scalar `A` or `[1, 2]`, now fails the whole hub walk.
   - **How:** the error comes from both the hub-wide step and every worktree reconcile, on every walk, even on a hub with no legacy account value to rename. `hubAccountLetters` runs unconditionally.
   - **Effect:** the claude module's own load refuses that file too, so the hub is already broken for launches. But the walk failure now also blocks every verb that runs `Ensure`, including the beam, orch, adopt and batten verbs (`internal/beamcli/cli.go`, `internal/orchcli`, `internal/adoptcli/check.go`, `internal/battencli/wire.go`).
   - **Fix:** read the list only when a rename needs it. Alternatively, on a malformed list, hold the number renames and log, instead of failing the walk.

Tool calls:
1. Read `boardengine.ReadTasks`, to confirm it walks the same entries as `RewriteEntrySettings`; my context lacked its body.
2. Listed the production callers of `hubreconcile.Ensure`, to judge the blast radius of a walk failure; my context lacked them.

I created no throwaway repositories.
