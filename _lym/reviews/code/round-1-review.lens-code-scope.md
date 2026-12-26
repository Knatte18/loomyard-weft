```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (lens code-scope).

**Goal points.** The answer key is the decision record alone, and it has no `Added after Discussion` entries.
- W1: a dev build writes, rewrites and removes no launcher from any of the named callers.
- W2: a verb whose result names a launcher action says that a dev build leaves the launchers alone.
- W3: the decision stands in one place.
- W4: the installed build's behaviour is unchanged.
- T1: extend the existing tests and add no new files.
- T2: cover a dev build that starts a hub while other hubs' launchers stand.
- T3: keep the `doc.go` files and the help texts of `lym machine start` and `lym claude account register` true.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| `internal/desktoplauncher/locate.go`: `IsDev` guard, `ErrDevBuild`, `Locate` doc | W1, W3, and W2 through the error text |
| `internal/machinecli/start.go`: warning "kept" becomes "added or removed" | W2 (the old wording is untrue for a dev build), but touches W4: see S1 |
| `internal/claudecli/machine.go`: unregister warning "kept" becomes "removed" | W2, but touches W4: see S1 |
| `internal/dobbyengine/launcher.go`: Debug log text | Forced by W1, since the old text named only a missing desktop |
| Comments in `launcher.go`, `start.go` and the `desktop` field in `machinecli/cli.go` | Forced by W1 |
| `doc.go` of `desktoplauncher`, `dobbyengine`, `machinecli`, `claudecli` | T3 |
| Help of `machine start` and `account register` | T3 |
| Help of `account unregister` | Forced by W1, which makes it stale |
| `docs/overview.md`, `docs/reference/claude-accounts.md` | Forced by W1 |
| `internal/dobbyengine/launcher_test.go`: dev build row, `hubLauncherTexts`, serial test function | T1, T2; the loss of `t.Parallel` is forced by the process-global channel |
| `internal/claudecli/operator_test.go`: dev build steps, `XDG_DESKTOP_DIR`, comments | T1, covering W1 and W2 |
| `internal/machinecli/start_test.go`: dev build row | T1, covering W2 |

No change traces to nothing.

**Goal points and what builds them**
- W1: the `Locate` guard. All three named callers get their `Desktop` through it: `dobbyengine/launcher.go:108`, `machinecli/cli.go:155` and `claudecli/machine.go:126` and `:142`.
- W2: the warnings of `machine start`, `register` and `unregister`, each of which carries the `ErrDevBuild` text.
- W3: the guard is the only `IsDev` check on this subject.
- W4: held, apart from S1.
- T1: met, with no new test file or test function.
- T2: the `DevBuildBesideAnotherHub` row.
- T3: the four `doc.go` files and both help texts.

**Findings**

- **S1. Severity LOW, class `scope`. Location: `internal/machinecli/start.go:206` and `internal/claudecli/machine.go:144`.**
  - **Summary:** on a machine with no desktop, an installed build now prints different warning text from `lym machine start` and `lym claude account unregister`, while the entry says "The installed build's behaviour is unchanged."
  - **Evidence:** both hunks change the shared `fmt.Sprintf` prefix, which `ErrNoDesktop` also passes through (`internal/desktoplauncher/locate.go:78`, `:86`, `:91`).
  - **Weighing it:** only the wording differs. The exit code, JSON fields and launcher actions are the same, and my context shows no reader of the old text. "No desktop launcher is kept" would be untrue for a dev build, and a separate wording per error would put a dev build branch in each caller, against W3. It can fairly be judged as forced by W2 and rejected.

No other scope findings.

Tool calls: none. Throwaway repositories created: none.
