```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I walked each function and branch the diff adds or changes and found one BLOCKING regression.

**Per function or branch: the case I ran, and the result**

- `battenshed` `Land.Call`, hand-off pre-step:
  - The hand-off returns `pauseReason` "pause honoured … goto myslug --to Land": `p.pause` records a wait and returns Stuck. `drive.go` `battenHandBackNotice` suppresses the notice by `PauseHonouredPrefix`, and `preGoto` admits `--to Land` because the run's own current row is Land. Correct.
  - The hand-off returns a cancel error: Call returns it as the hard error. Correct.
- `handOffFriction`:
  - `Copy` nil: no-op. Correct.
  - `Enabled` errors: warns and goes on. Correct.
  - `Enabled` false: no-op. Correct.
  - Lock acquire errors: `acquirePolled` returns a non-paused reason, which warns and goes on. Correct.
  - Lock still held past the bound: warns and goes on. Correct.
  - Pause: the reason is returned. Correct.
  - `Copy` errors halfway: names already renamed stay in the mark, and a warning is logged. Correct.
  - `Enabled` nil with `Copy` set would panic. The field doc states the contract, and every caller sets both, so this is no finding.
- `acquirePolled`:
  - Bound 0 (land lock): no deadline, and the reasons are relabelled but carry the same text. Correct.
  - Bound 10m, never acquired, `Now` advanced by `Sleep`: the first check runs at `Now == start`, polls double 1s, 2s, 4s up to 30s, and the call exits once `!Now.Before(deadline)`, overshooting by at most one poll. Correct.
  - `Now` nil: `NewLand` defaults it to `time.Now`. Correct.
- `readFrictionHanded`:
  - Mark absent: nil. Correct.
  - Unreadable: warn, nil. A full re-copy follows, which is idempotent through rename. Correct.
  - Empty lines: skipped. Correct.
  - The mark is read after the lock is held, since the argument is evaluated after acquire. Correct.
- `addFrictionHanded`:
  - `MkdirAll`, open or write fails: warn. The cost is one re-copy that overwrites the same name. Correct.
  - Crash between rename and append: the next run re-copies the same name in place. Correct.
- `friction.CopyNotes`:
  - Absent `srcDir`: nil, and `dstDir` is not created. Correct.
  - `ReadDir` fails with another error: wrapped. Correct.
  - Leftover `x.md.copying` in `dstDir`: removed first. Correct.
  - A subdirectory, a non-`.md` file, `ReportFileName`, a skipped name, or a symlinked `.md` (not regular): each skipped. Correct.
  - `WriteFile` or `Rename` fails: returns the error, the earlier renames stay, and the temp file stays until the next call. Correct.
  - `renamed` nil: guarded. Correct.
- `battencli` `frictionHandOff`:
  - `locateTask` fails in `Enabled` or `Copy`: the error is returned and becomes a warning. Correct.
  - `loom.friction.model` is "": disabled. Correct.
- `tryWriteLock`:
  - Directory missing: `MkdirAll`. Correct.
  - Contended: nil, false, nil. Correct.
- `window.go` `reopenWindow` and `windowClosed`:
  - Current row Close-Window or Land, `close_window` true: no reopen. Correct.
  - Same rows, `close_window` false: falls through to the reopen. Correct.
  - Run-Shed with Close-Window in its history: reopens. Correct.
  - **Worktree-Teardown resumed with the pair gone, which `ownerPreflight` lets through: wrong.** See finding 1.
- `battenSwitch`: a value that is not a bool, or a failed read, returns an error naming the key. Correct, but it now runs before the client check. See finding 1.
- `cancel.go` `childReachedParent`: Close-Window with the child Done counts as past Run-Shed. Correct.
- `pairteardown` `read`: Close-Window counts as `BattenStarted` and not `battenAtLanding`. Correct.
- `reedengine` `DetachClients`:
  - No session: 0, nil. Correct.
  - Session with no clients: 0, nil. Correct.
  - One client: `detach-client -s =session` detaches every client of that session and returns 1. Correct.
  - `list-clients` fails: wrapped error. Correct.
  - `detach-client` missing: error. See finding 2.
- `reedcli` `detachCmd`:
  - Directory not a directory: error envelope. Correct.
  - Resolve fails: error envelope. Correct.
  - Success: Ok with the detached count. Correct.
- Close-Window recipe row: Command engine, `entry_gate` set, `on_done` Land. Run-Shed's `on_done` now names Close-Window. Correct.

**Findings**

1. **BLOCKING, design.** `internal/battencli/window.go:35` (`reopenWindow`, which calls `windowClosed`):
   - **What breaks:** a `lym batten run` that resumes a run at Worktree-Teardown with its task worktree already gone is now refused with an error. Before this diff it went on to finish the teardown.
   - **Why:** `windowClosed` matches `NameWorktreeTeardown` and reads `batten.close_window` through `Env.Setting`. That closure calls `locateTask()` (`internal/battencli/wire.go:1629-1634`), and `presentTaskWorktreePath` refuses an absent worktree (`wire.go:207-215`).
   - **How it reaches the run:** `battenSwitch` turns that refusal into an error (`window.go:81-83`), and `battenPreRun` returns it (`arm.go:835`).
   - **The path it breaks:** `ownerPreflight` explicitly lets a teardown resume through when its pair is gone (`owner.go:259-266`, the "teardown resume with its pair gone" route).
   - **What the old code did:** it called `clientAttached` first, whose `locateTask` failure only warned and returned nil (old `arm.go` `reopenWindow`, deleted lines 34-38 of the battencli diff).
   - **Fix:** check the client before reading `close_window`, or have `windowClosed` treat a failed setting read as closed with a warning. Alternatively, leave Worktree-Teardown out of the setting read, since no window can be reopened over a removed pair.

2. **LOW, consistency.** `internal/reedengine/probe.go:93` with `optionalSubcommands`:
   - With `detach-client` now listed, a multiplexer that lacks it logs "multiplexer lacks an optional subcommand, the key bindings that need it are not pinned". That misnames the effect: what fails is `lym reed detach`, not a key binding.
   - `DetachClients` returns the failed call's error (`internal/reedengine/attach.go:245-246`), and `detachCmd` turns it into a failure envelope (`internal/reedcli/detach.go:56-59`).
   - The Close-Window row still ends Done with a warning through the Command row's warn-and-pass path (`shedadapters/command.go:151`). The row's outcome is therefore correct, but the probe's warning wording is wrong for this subcommand.

**Tool calls**

1. `NewLand` defaults and the batten `Setting` wiring in `land.go` and `wire.go`: the manifest did not show whether `Now` defaults or how `Env.Setting` resolves.
2. `wire.go:1620-1660`, the `Env.Setting` and `clientAttached` closures: needed to see what both do with an absent task worktree.
3. `locateTask` and `lymcwd.NamedWorktree`: to check whether locating a gone worktree errors.
4. `taskWorktreeLocator`: the locator's body was not in context.
5. `taskWorktreeLocation` and `presentTaskWorktreePath`: to confirm the first call refuses an absent worktree.

I created no throwaway repositories.
