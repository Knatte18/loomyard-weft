---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountenv.go#accountLaunch
    summary: Inside an area whose supervisor did not set LYM_STATE_HOME, such as one booted by a binary before this change and still running after the upgrade, the launch still exports XDG_STATE_HOME as the area's claude-state, so every lym call the session runs reads and writes a second, empty lym state under it
    fix: "In `accountLaunch`'s area branch (accountenv.go, the `stateHome, _, err := c.areaDir(stateHomeAreaDirName)` lines), set `stateHome` only when `filepath.IsAbs(os.Getenv(standalonestate.StateHomeEnv))`; otherwise return `accountEnv{dir: dir, tmpDir: root.Path()}` as before this change. claudeengine already imports `internal/standalonestate` (accountregistry.go), and `StateHomeEnv` is exported. Add one row to `TestPrepare_ExportsTheResolvedAccount` (accountenv_test.go): inside an area with `LYM_STATE_HOME` unset, the lines hold no `XDG_STATE_HOME`; set `LYM_STATE_HOME` to an absolute temp path in the existing in-area rows, which then need `t.Setenv` and so cannot run in parallel. Unverified: whether that test's rows run in parallel today."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/accountenv.go#statement
    summary: The board entry asks for a setting only Claude's process sees, but the open-session launch exports XDG_STATE_HOME as a statement into the pane's shell, so the shell and every program started in it after Claude exits keep the area's claude-state as their state home
    fix: "Drop `stateHome` from `accountEnv.statement`, so its tmpDir case serves both, and apply it to the claude command alone on the open-session lines. In `OpenLaunch` (command.go, around `fresh := buildOpenCmd(...)` and `resumeLine := buildOpenCmd(...)`), wrap `fresh` and `resumeLine` with `sh.WithEnv(stateHomeEnv, account.stateHome, …)` when `account.stateHome != \"\"`, before they go into `sh.Chain` and `sh.OrElse`. Leave `wrap`, which already scopes the variable to the command, as it is. Extend the open-launch test's in-area case, if one exists, to assert that `XDG_STATE_HOME` appears only as a prefix of the claude command; unverified: whether `TestOpenLaunch` has an in-area case."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/testkit/tmuxkit/tmuxkit_test.go#TestSetEnv
    summary: No test pins that tmuxkit clears LYM_STATE_HOME, the one guard that stops a suite run inside an area from writing the host's real lym state, since LYM_STATE_HOME wins over every test's own XDG_STATE_HOME
    fix: "In `TestSetEnv` (tmuxkit_test.go:51), `t.Setenv(\"LYM_STATE_HOME\", \"/host/state\")` before the call to `setEnv(dir)`, then assert that `os.LookupEnv(\"LYM_STATE_HOME\")` reports the variable unset. Unverified: that the test fails once the `os.Unsetenv(lymStateHomeEnv)` line in `setTempEnv` is removed; check it by removing the line locally."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/areacli/area_test.go#TestArea
    summary: No test pins that the supervisor hands the area's processes the host's state base as LYM_STATE_HOME; TestEnv only shows that Env copies whatever roots.StateHome holds, and a broken wiring would split lym's state once a Claude session moves XDG_STATE_HOME
    fix: "In `TestArea` (area_test.go:561), at a point where a process runs inside the area, assert that its environment holds `LYM_STATE_HOME` equal to `standalonestate.UserStateHome()` taken in the test process. Unverified: whether `TestArea` already reads an inside process's environment, and the tier it runs at; run it with `lym gate test` naming `./internal/areacli` and that one test."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/areaengine/grants_test.go#TestGrants
    summary: The default grant's path in template.yaml and claudeengine's stateHomeAreaDirName repeat the literal claude-state, and no test ties them, so a rename on one side passes every test while the launch exports a directory with no write rule
    fix: "Add an assertion to an existing test that pins the template's `claude-state-home` grant path to `{area}/` joined with the directory the Claude launch exports. The YAML cannot name the Go constant, and areaengine cannot import claudeengine. Put the check where both are reachable: in claudeengine's `TestPrepare_ExportsTheResolvedAccount`, load the default area config with `areaengine.HubConfig` on a hub with no own area file, and assert that `areaengine.AreaWriteDirs(cfg.Grants, areaRoot)` holds the exported `XDG_STATE_HOME` value. Unverified: that claudeengine's tests may import areaengine's config loader without a cycle; claudeengine imports areaengine in production (claudeengine.go `areaengine.EngineConfigDir`), so the import itself exists."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-isolation.md:76
    summary: The test-isolation background says tmuxkit.Main isolates per-user state by pointing XDG_STATE_HOME at its directory, but no longer says it also clears LYM_STATE_HOME, which would otherwise win inside a closed area
    fix: "After the sentence at pattern/PATTERN-test-isolation.md:76-78, add one line: `Main` also clears `LYM_STATE_HOME`, which a closed area sets and which lym reads ahead of `XDG_STATE_HOME`."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:32
    summary: The doc gives lym's per-user state directory as ~/.local/state/lym unless XDG_STATE_HOME names another base, leaving out that an absolute LYM_STATE_HOME now comes first
    fix: "At docs/gate-farm.md:32, name the base as an absolute `LYM_STATE_HOME`, else an absolute `XDG_STATE_HOME`, else `~/.local/state`, the order `standalonestate/doc.go` states."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/areacli/start.go#makeAreaWriteDirs
    summary: makeAreaWriteDirs creates each write grant's directory through mkdirBeneath at mode 0755, so other local users can read the Claude state kept in claude-state, while the launch creates the area's Claude config directories 0700
    fix: "Create the leaf directory of each write grant at 0700. mkdirBeneath (beneath_linux.go) takes no mode and is shared with other start steps, so either add a mode parameter and pass 0o755 at its existing callers and 0o700 from makeAreaWriteDirs, or chmod the leaf after mkdirBeneath through a file opened with areaengine.OpenBeneath. Unverified: whether an existing directory left from a 0755 creation should be tightened too; tightening it on every start is the simpler rule."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/standalonegeom/doc.go:9
    summary: The package doc lists what Derive reads as XDG_STATE_HOME, HOME and LOCALAPPDATA, but Derive now reads LYM_STATE_HOME first
    fix: "At internal/standalonegeom/doc.go:9, add `LYM_STATE_HOME` ahead of `XDG_STATE_HOME` in the list of variables Derive reads."
---

### [BLOCKING] A launch in an area without LYM_STATE_HOME moves lym's own state

**Location:** `internal/shuttleengine/claudeengine/accountenv.go#accountLaunch`

**Issue:** `LYM_STATE_HOME` reaches an area's processes only through `areaengine.Env`, which runs once, when the supervisor boots (`areacli/inside.go`, `supervise`).
An area booted before this change keeps running across a binary upgrade, and its tmux server and panes carry no `LYM_STATE_HOME`.
The new binary's launch exports `XDG_STATE_HOME={area}/claude-state` unconditionally inside an area.
Every lym call the session's hooks, status line and tools run then takes `stateHomeFromEnv`'s fallback and resolves `UserStateDir` to `{area}/claude-state/lym`.
That directory holds no hub registry and no Claude account records, and a session with hub-wide write creates a second copy there.
This is exactly the outcome the board entry exists to prevent: moving lym's state for every lym call Claude's tools run.
The window closes only when the operator restarts the area, and nothing tells them to.

### [MEDIUM] The open-session line exports Claude's state home into the pane shell

**Location:** `internal/shuttleengine/claudeengine/accountenv.go#statement`

**Issue:** `OpenLaunch` chains `account.statement(sh)` ahead of the claude command (`command.go:549-552`), and `statement` now exports `XDG_STATE_HOME` too.
The export lives in the pane's shell, so after Claude exits the shell and anything started from it, lym aside, keep the area's `claude-state` as their state home.
The board entry asks for "a setting only Claude's process sees"; the `wrap` form used by the other launches already meets it.
Claude's own child processes inheriting the variable is unavoidable and is what the `LYM_STATE_HOME` preference answers; the pane shell is not.

### [MEDIUM] Nothing pins tmuxkit's clearing of LYM_STATE_HOME

**Location:** `internal/testkit/tmuxkit/tmuxkit_test.go#TestSetEnv`

**Issue:** Every test package that sets `XDG_STATE_HOME` or `HOME` runs under `tmuxkit.Main`, so the one `os.Unsetenv` in `setTempEnv` is all that keeps a suite run inside an area off the host's real lym state.
`TestSetEnv` checks the variables `setEnv` sets but not this one, so dropping the line breaks no test and the next in-area suite run writes the operator's registry and account records.

### [MEDIUM] Nothing pins the supervisor's LYM_STATE_HOME wiring

**Location:** `internal/areacli/area_test.go#TestArea`

**Issue:** `TestEnv` covers `Env` given a `StateHome`; no test covers that `supervise` passes the host's `UserStateHome` into it.
A regression there yields an empty `LYM_STATE_HOME`, which lym ignores as relative, and the state split of F1 follows for every Claude session in the area.

### [LOW] The claude-state name is repeated with nothing tying the copies

**Location:** `internal/areaengine/grants_test.go#TestGrants`

**Issue:** `PATTERN-code-conventions` asks for one named constant for a name that can go stale.
The template's grant path is config data and cannot name a Go constant, so this is no outright violation of the entry, but the two copies need a test to keep them in step.
`grants_test` and `accountenv_test` each assert their own literal, so a rename on one side passes both while the launch points at a directory with no write rule.

### [LOW] The test-isolation background misses the LYM_STATE_HOME clearing

**Location:** `pattern/PATTERN-test-isolation.md:76`

**Issue:** The background describes how `Main` keeps tests off the operator's per-user state through `XDG_STATE_HOME` alone; the diff adds a second step, clearing `LYM_STATE_HOME`, that the rule document does not name.

### [LOW] The gate-farm doc states the old state-base order

**Location:** `docs/gate-farm.md:32`

**Issue:** The doc says lym's state directory is `~/.local/state/lym` unless `XDG_STATE_HOME` names another base; an absolute `LYM_STATE_HOME` now wins over both.

### [LOW] A write grant's directory is created world-readable

**Location:** `internal/areacli/start.go#makeAreaWriteDirs`

**Issue:** `mkdirBeneath` creates each level at 0755, so `claude-state`, which holds Claude Code's session state, is readable by other local users.
The same launch creates the area's Claude config directories at 0700 (`accountenv.go`, `os.MkdirAll(dir, 0o700)`), and the XDG Base Directory specification asks for 0700 on a state directory it creates.

### [NIT] standalonegeom's doc omits LYM_STATE_HOME

**Location:** `internal/standalonegeom/doc.go:9`

**Issue:** The doc lists the variables `Derive` reads and leaves out the one it now reads first.

## Rejected

- The way-forward texts in `creelcli/hubdirectory.go`, `areacli/hub.go` and `cliwire/module.go` name only `XDG_STATE_HOME`: inside an area `LYM_STATE_HOME` is always absolute, so those failures are reached only where `XDG_STATE_HOME` and `HOME` decide, and the advice holds.
- lym's own state lookup outside `standalonestate`: every reader of per-user state, the hub registry and the Claude account registry included, goes through `UserStateDir` or `Derive`; `farmserve`'s `XDG_STATE_HOME` is a farm child's own home and no lym lookup.
- `makeAreaWriteDirs` on a link, a file in the way, a grant equal to `{area}` or one escaping it: `RESOLVE_NO_SYMLINKS|RESOLVE_BENEATH` refuses links, a file fails the `O_DIRECTORY` open with the way forward the error names, `{area}` itself is a harmless mkdir, and `within` drops a path that cleans to outside.
- The supervisor's base against the area's geometry: the supervisor inherits `lym area start`'s environment, so `UserStateHome` there and the state directory `placesOf` resolved come from the same variables.
- A hub that replaces or removes the `claude-state-home` grant: the launch still exports the directory, and Claude Code then cannot write its state there, as it could not before this change; lym's state is unaffected while `LYM_STATE_HOME` is set, which F1 makes the precondition.
- Other providers: only `claudeengine` exports `XDG_STATE_HOME`, and no other engine's launch changes.
- Test packages that isolate state without the kit: every test package that sets `XDG_STATE_HOME` or `HOME` runs under `tmuxkit.Main`.
- Change description, door `two-way` and blast radius `area`: the diff adds an environment variable and a default grant, deletes no data and pushes nothing; an older binary ignores `LYM_STATE_HOME` and an area booted by one is F1's case.
