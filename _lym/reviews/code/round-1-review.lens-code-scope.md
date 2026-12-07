```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the board entry's goal points (code-scope lens).

**Decisions.** The answer key is a decision record alone, with no `Added after Discussion` entries.
- **G1**: lym points Claude's state home at a per-hub directory through a setting only Claude's process sees.
- **G2**: lym's own state lookup ignores that setting, by preferring a `LYM_*` state variable kept in the area environment over `XDG_STATE_HOME`.
- **G3**: lym's area grant list gains a write grant on that per-hub directory.

**Changes and what they trace to**
- **C1**: `standalonestate` reads `LYM_STATE_HOME` ahead of `XDG_STATE_HOME`, adds `UserStateHome`, and changes its doc and tests. Traces to G2.
- **C2**: `areaengine.Env` sets `LYM_STATE_HOME` and drops the host's value; `supervise` passes it in `EnvRoots.StateHome`; `env_test`, `areaengine/doc.go` and the `area-contract.md` paragraph change with it. Traces to G2 ("kept in the area environment").
- **C3**: the Claude launch exports `XDG_STATE_HOME` as `{area}/claude-state` inside an area; `accountEnv.stateHome` and the `statement` and `wrap` changes, the `command.go` comment, the `claudeengine/doc.go` paragraph and the `accountenv_test` rows go with it. Traces to G1.
- **C4**: the `claude-state-home` default grant in `template.yaml`, the default name in `grants_test`, the `areaengine/doc.go` line and the `area-contract.md` defaults line. Traces to G3.
- **C5**: `makeAreaWriteDirs`, `AreaWriteDirs` and its test, the move of `GrantPathPattern` out of `areacli`, and the template and `area-contract.md` lines on creating the directory. Forced by G3: a path that does not exist gets no Landlock rule, and a narrowed session has no hub-root write to create the directory itself, so without C5 the G3 grant does nothing on the first start. It is generic over every write grant in `{area}`, but that is the implementation of the forced step, not added scope.
- **C6**: `tmuxkit.setTempEnv` clears `LYM_STATE_HOME`. Forced by C1, since without it a test's own `XDG_STATE_HOME` would lose to the area's value.

**Decisions and the changes that build them**
- G1: C3. Only partly built; see finding 1.
- G2: C1 and C2.
- G3: C4, with C5 making it effective.

No change traces to nothing, and no decision is left unbuilt.

**Findings**

1. MEDIUM, class `scope`, `internal/shuttleengine/claudeengine/accountenv.go:385-386` (`accountEnv.statement`).
   G1 asks for a setting only Claude's process sees, but the open-session launch exports `XDG_STATE_HOME` into the pane's shell as a standalone statement. `OpenLaunch` builds `Cmd` and `ResumeCmd` as `sh.Chain(exportTTL, exportSubagentTTL, accountStatement, …)` at `command.go:549-552`. The pane shell, and every process started from it after Claude exits, keeps `XDG_STATE_HOME={area}/claude-state`. Any XDG-aware program in that pane then writes its state there.
   The `wrap` path (`accountenv.go:394-396`, used at `command.go:383` and `command.go:674`) applies the variable to the Claude command alone and meets G1.
   Fix: apply `XDG_STATE_HOME` in the open-session line with `sh.WithEnv` on the `claude` command, not through `statement`. `CLAUDE_CONFIG_DIR` and `CLAUDE_CODE_TMPDIR` can stay as statements, as they were before this diff.

Tool calls:
- One grep in `claudeengine`, `reedengine` and `shuttleengine` for `OpenLaunch`/`Prepare` and how a launch line is run. My context showed only the `command.go:540-560` span, not which entry point builds the statement-form line or how reed runs it.

No throwaway repository was created.
