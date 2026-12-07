```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I found what reads or describes it and checked whether the diff left any of that stale.

**Per change, the set found**

- **`standalonestate`: `LYM_STATE_HOME` is read before `XDG_STATE_HOME`, plus the new `UserStateHome` and `stateHomeFor`.**
  - Every caller of `UserStateDir` and `Derive` resolves state through `standalonestate` (`areacli`, `areaengine`, `cliwire`, `creelcli`, `hubgeom`, `machinecli`, `claudeengine/accountregistry`, `slack*`, `kwinplace`, `desktoplauncher`, `gatecli`, `cmd/lym`). No Go code outside it builds `.local/state` or reads `XDG_STATE_HOME` for lym state. **Covered.**
  - `farmserve/language.go:280` sets `XDG_STATE_HOME` for a farm child's own environment, not as a lym lookup. **Not affected.**
  - `standalonestate/doc.go` is updated. **Covered.**
  - `standalonegeom/doc.go:9` still says "Derive reads the live XDG_STATE_HOME, HOME and LOCALAPPDATA". **Stale (NIT).**
  - `docs/gate-farm.md:32` still says the state directory is "`~/.local/state/lym` unless `XDG_STATE_HOME` names another base". **Stale (LOW).**
  - The way-forward texts in `creelcli/hubdirectory.go:63,101`, `areacli/hub.go:45` and `cliwire/module.go:120,123` name only `XDG_STATE_HOME`/`HOME`. In each failure case they still reach, those texts are still accurate, because the area always sets `LYM_STATE_HOME` to an absolute path. **Not a finding.**
- **`areaengine.Env` sets `LYM_STATE_HOME` and drops the host's value; `EnvRoots.StateHome` is new.**
  - The only caller is `areacli/inside.go:146`, and the diff passes the value there. `env_test.go` is updated. `docs/area-contract.md:45-48` and `areaengine/doc.go:94-95` are updated. **Covered.**
- **`tmuxkit.setTempEnv` clears `LYM_STATE_HOME`.**
  - The tmuxkit doc comment is updated. **Covered.**
  - `pattern/PATTERN-test-isolation.md:76-78` still describes `Main` as isolating state through `XDG_STATE_HOME` alone. **Stale (LOW).**
  - The `accountkit.go:37` doc is still accurate.
- **`globMeta` moved to `areaengine.GrantPathPattern`.** The one old use site, `areacli/geometry.go:274`, is updated and no other reference remains. **Covered.**
- **`areaengine.AreaWriteDirs` and `areacli.makeAreaWriteDirs`.** The template comment, `areaengine/doc.go` and `docs/area-contract.md:78` are updated. **Covered.**
- **New default grant `claude-state-home` in `template.yaml`.**
  - `grants_test` checks the default list; `docs/area-contract.md:89` and `areaengine/doc.go:42` are updated. **Covered.**
  - The path element `claude-state` is also fixed in `claudeengine`'s `stateHomeAreaDirName`. **One finding below.**
- **The Claude launch exports `XDG_STATE_HOME` (`accountEnv.stateHome`).**
  - `accountEnv.statement`/`wrap` are called from `command.go:79,383,549,674`; every launch path takes the new field. `accountenv_test` is updated. `claudeengine/doc.go:239-242` and the `command.go:350` doc are updated. **Covered.**
- **Commit messages.** The range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. **No finding.**
- **Declared PATTERN changes.** The directive declares none. **No finding.**
- **Stencils.** The diff changes none. **No finding.**

**Findings**

1. **LOW, consistency** — `pattern/PATTERN-test-isolation.md:76-78`.
   - Summary: the test-isolation rule says `tmuxkit.Main` points `XDG_STATE_HOME` at the run directory so no test writes the operator's state. It does not say that `Main` now also clears `LYM_STATE_HOME`, which would otherwise win inside a closed area.
   - Evidence: `pattern/PATTERN-test-isolation.md:76`; `internal/testkit/tmuxkit/tmuxkit.go:606,613`.
2. **LOW, consistency** — `docs/gate-farm.md:32`.
   - Summary: the operator doc gives the per-user state directory as "`~/.local/state/lym` unless `XDG_STATE_HOME` names another base". An absolute `LYM_STATE_HOME` now takes precedence, so the doc's resolution rule is incomplete.
   - Evidence: `docs/gate-farm.md:32`; `internal/standalonestate/standalonestate.go:159-163`.
3. **LOW, consistency** — `internal/shuttleengine/claudeengine/accountenv.go:33` together with `internal/areaengine/template.yaml` (the `claude-state-home` path).
   - Summary: the directory the launch exports and the default grant's path repeat the same `claude-state` literal in two places, and no test ties them together.
   - `grants_test` and `accountenv_test` each assert their own literal, so a rename of one side passes both tests while the launch points at a directory with no write rule.
   - `PATTERN-code-conventions` asks that a name that can go stale be "one named constant". The YAML template cannot reference a Go constant, so the fix is a test that pins the template's grant path to `stateHomeAreaDirName`.
   - Evidence: `accountenv.go:33,316`; `template.yaml` `claude-state-home` entry; `grants_test.go` (`want := []string{"/h/.lym/area/claude-state"}`); `accountenv_test.go:431`.
4. **NIT, consistency** — `internal/standalonegeom/doc.go:9`.
   - Summary: the package doc lists what `Derive` reads as `XDG_STATE_HOME`, `HOME` and `LOCALAPPDATA`. It now also reads `LYM_STATE_HOME`.
   - Evidence: `internal/standalonegeom/doc.go:9`; `internal/standalonestate/standalonestate.go:59`.

**Tool calls**

1. `grep` of `docs`, `pattern`, `PATTERN.md` and stencils for `XDG_STATE_HOME`, plus reads of `PATTERN-test-isolation.md:70-82`, `standalonegeom/doc.go` and `accountkit.go:30-45`. The manifest held only grep lines for these, not the surrounding text.
2. A read of `docs/gate-farm.md:28-36` and a grep of `tmuxkit_test.go` for the environment variables it checks. The doc's context and the test's variable list were not in my context.

I created no throwaway repositories.
