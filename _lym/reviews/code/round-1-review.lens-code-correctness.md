```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Function and branch list**

- `standalonestate.Hash8` / `hash8For`: tried a relative target (`errRelativeTarget`), an empty target (refused, since `""` is not absolute), an absolute path that does not exist (cleaned and hashed), and goos `windows` (lower-cased before hashing). All correct.
- `standalonestate.derive` after the refactor: a relative target returns `("", "", err)`, and a valid target gives the same hash as before. Correct.
- `Engine.launchScriptDir`: tried `UserStateDir` failing (HOME unset, wrapped error), an empty `AnchorPath` (the `Hash8` error is wrapped and names the empty path) and a valid path. Correct.
- `launchScriptPath`: tried guid `g`, which gives `<dir>/g.sh`. Then guid `../../../<worktree>/.lym/x`, which `filepath.Join` cleans to a path outside `launchDir`. **Not correct** (F1).
- `stageLaunchScript` with a blocked directory: logs a warning and returns the composed line. Correct.
- `Engine.removeLaunchScripts`: tried nil guids (no-op), a directory that cannot be resolved (warns and returns) and a missing file (silent). Correct, except for the traversal case under F1.
- `launchStrandLocked` when the directory cannot be resolved: `payload = composedLine` and a warning is logged. That part is correct. If the line also holds a control character, the error names the directory `""`. **Misreported** (F2).
- `launchStrandLocked` when the write succeeds: the source statement is typed. Correct.
- `Down` cleanup: tried a directory that cannot be resolved (warns, Down still succeeds) and a `RemoveAll` failure (warns). Correct. If `serverErr` returns early, the scripts are left behind, as they were before the diff.
- Call sites in `replace.go`, `strand.go` (add, remove, `AddStrandUnless`): these only changed to the new method. Correct.
- Tests: in `TestLaunchStrandLocked_WriteFailureSendsTheFullLine`, the regular file at `launchDir` makes `MkdirAll` fail with ENOTDIR, so the test covers the degrade path. The `filepath.Rel` outside-the-worktree assertion is correct when `tmuxkit.Main` points `XDG_STATE_HOME` at a temporary directory. In `TestStageLaunchScript_WriteFailureDegrades`, the `blocker/launch` path fails `MkdirAll`. All correct.

**Findings**

F1. BLOCKING, design, `internal/reedengine/panebin.go:356` (`launchScriptPath`).
The strand GUID is joined into the path without any check, and it comes from `reed.json`, which the strand's own session can write.
- `LoadState` (`internal/reedengine/state.go:157-169`) does not validate GUIDs.
- A revive takes the loaded strand's GUID (`launchRevivedLocked`, `internal/reedengine/lock.go:108-113`) and passes it to `launchStrandLocked` → `stageLaunchScript`.
- A confined session can therefore set a GUID like `../../../../<worktree>/.lym/s`. The script then lands inside the worktree, the pane types `. '<worktree>/.lym/s.sh'`, and the session can swap the file before the shell sources it. That is the gap this change exists to close.
- The same input lets `removeLaunchScripts` delete any `*.sh` file the user can write (`panebin.go`, `os.Remove(path)`).
- Fix: refuse a GUID that is not one plain path element (no separator, not `.` or `..`). Alternatively, check that the joined path's parent is `launchDir`, and degrade to typing the line, or refuse, when it is not.
- Evidence: `internal/reedengine/doc.go:116-118` (the stored line lies in a file the session can edit), `internal/reedengine/lock.go:108-113`, `internal/reedengine/state.go:157-169`.

F2. LOW, design, `internal/reedengine/spawn.go` (control-character refusal in `launchStrandLocked`).
When `launchScriptDir` fails, `launchDir` is `""`. The refusal then tells the operator to make the launch script directory `""` writable, which points nowhere.
- Fix: name the directory only when it was resolved. Otherwise say that the directory could not be resolved and include that error.
- Evidence: the `spawn.go` `launchStrandLocked` body (the `payload := composedLine` / `launchDir, err :=` block and the `fmt.Errorf(... %q ..., launchDir)` call).

**Tool calls**
- Read the `spawn.go` `launchStrandLocked` body and the `shell/posix.go` `Source` implementation. The context held only the diff hunks, not the full body around the refusal, nor how the source statement quotes the path.

No throwaway repositories were created.
