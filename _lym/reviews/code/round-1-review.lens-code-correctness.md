```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function or branch the diff adds or changes on a concrete input.

**Per function or branch, the case run, correct or not:**
- `standalonestate.stateHomeFromEnv`:
  - `LYM_STATE_HOME=/a/b/` returns `/a/b/`, and `stateHomeFor` cleans it to `/a/b`: correct.
  - `LYM_STATE_HOME=rel` with `XDG_STATE_HOME=/x` returns `/x`: correct.
  - Both unset returns `""`, which falls through to the HOME branch: correct.
- `standalonestate.stateHomeFor` / `stateRootFor`:
  - an absolute XDG value gives `Clean(x)`, and `stateRootFor` joins `lym`; the result equals the old `Join(x,"lym")`: correct.
  - With `HOME=""` and XDG relative it returns `errMissingStateHome`, as before: correct.
  - `HOME=rel` returns `errRelativeHome`, as before: correct.
  - The Windows branch is untouched: correct.
- `standalonestate.UserStateHome`: when `os.UserHomeDir` fails and no state variable is set, home is `""` and it returns `errMissingStateHome`. The error is not swallowed, so the result is correct. The text never names `LYM_STATE_HOME`, which is harmless.
- `standalonestate.Derive`: it is called with `stateHomeFromEnv()` in place of the raw XDG value. `derive`/`stateDirFor` still apply their own `IsAbs` checks. Correct.
- `areaengine.Env`:
  - A host `LYM_STATE_HOME=/elsewhere` that `KeptNames` also lists is dropped, and the roots value is appended once: correct.
  - Empty `roots.StateHome` would emit `LYM_STATE_HOME=`, but its only caller, `supervise`, always sets it, and lym ignores an empty value as relative: correct.
- `areacli.supervise`:
  - A `UserStateHome` failure returns a wrapped error with a way forward: correct.
  - The supervisor is started by `exec.Command` and inherits the env of `lym area start` (`start.go:323`), so the base matches the one `placesOf`/geometry resolved: correct.
- `areaengine.AreaWriteDirs`:
  - Default grants plus `{area}/logs/*.log` (write), `{area}/notes` (read) and `/srv/out` (write) give `[/h/.lym/area/claude-state]`: correct.
  - A grant using `~`/`{lym_config}` with empty places: `ExpandGrantPath` errors, and the grant is skipped. Correct, since such a path is not in `{area}`.
  - `{area}/../x` cleans to outside the area, `within` is false, and the grant is skipped: correct.
  - A grant equal to `{area}` itself returns the area dir: correct (harmless mkdir).
- `areacli.makeAreaWriteDirs`:
  - The relative path is `.lym/area/claude-state`, and `mkdirBeneath` creates each level with `RESOLVE_NO_SYMLINKS|BENEATH` (`openbeneath_linux.go:29`).
  - A file in the way: `Mkdirat` gets EEXIST, then the `O_DIRECTORY` open fails with ENOTDIR and the error is returned. The way forward fits: correct.
  - A symlink in the way gives ELOOP and is refused: correct.
  - Existing start code already uses `mkdirBeneath` on the same hub paths (`start.go:245`, `start.go:291`): consistent.
  - Created mode is 0755; see F2.
- `areacli.start` ordering: dirs are created before `hostGeometry`, so the grant's path exists when it is resolved. They are created even when a later refusal stops the start, which is harmless (idempotent): correct.
- `claudeengine.accountLaunch` (area branch):
  - `areaDir("claude-state")` fails only where `areaConfigDir` already succeeded, so the new error path is unreachable after the onboarding write and leaves no half state: correct.
  - With `LYM_STATE_HOME` unset in the launching environment, it still exports `XDG_STATE_HOME`: incorrect, see F1.
- `accountEnv.statement` / `wrap`: with `stateHome` set (only together with `tmpDir` and `dir`), both chain or wrap all three variables, with `dir` outermost: correct.
- `tmuxkit.setTempEnv`: it unsets `LYM_STATE_HOME` on both the Windows and non-Windows paths (`setEnv` calls `setTempEnv`, `tmuxkit.go:628`): correct.

**Findings**

F1. MEDIUM, design. `internal/shuttleengine/claudeengine/accountenv.go:314-318`. A Claude launch inside an area exports `XDG_STATE_HOME` without checking that the area's environment sets `LYM_STATE_HOME`.
- Consider an area whose supervisor was booted by a binary from before this change, still running after the upgrade: its tmux server and panes carry no `LYM_STATE_HOME`.
- The new binary's launch still moves `XDG_STATE_HOME` to `{area}/claude-state`. For the open-session form, `command.go:549` exports it into the pane shell itself.
- Every lym call the session's hooks, status line and tools run then resolves `UserStateDir` to `{area}/claude-state/lym` (`standalonestate.go` `stateHomeFromEnv`). That empty directory replaces the host's hub registry and Claude account registry.
- Usage and ledger writes then split into a second copy.
- Evidence: `areaengine/env.go:129` is the only setter of `LYM_STATE_HOME`, and it runs only at supervisor boot (`areacli/inside.go:132-152`).
- Fix: export the state home only when the launching process's environment holds an absolute `LYM_STATE_HOME`. Otherwise leave the line as before, or refuse with the way forward `lym area stop` then `lym area start`.

F2. LOW, design. `internal/areacli/start.go:148` via `beneath_linux.go:52`. `makeAreaWriteDirs` creates Claude Code's state home with mode 0755, so other local users can read the session state Claude keeps there.
- The same launch creates the account config dirs 0700 (`accountenv.go:354`).
- The XDG Base Directory spec asks for 0700 when a state directory is created.
- Fix: create a write grant's directory 0700, or at least the leaf.

Tool calls:
1. `HubAreaDir`, `OpenBeneath`, the `spawnSupervisor` env and tmuxkit `setEnv`: needed to trace `makeAreaWriteDirs` symlink handling and how the supervisor gets its env. The manifest lacked their bodies.
2. Other `mkdirBeneath` callers, `derive`'s XDG handling and `ExpandGrantPath`: needed for the `AreaWriteDirs` expansion and error paths. The manifest lacked them.

No throwaway repositories created.
