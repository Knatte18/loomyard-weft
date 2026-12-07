```yaml
lens: code-scope
outcome: reported
```

Scope trace for the code-scope lens: each change in the diff mapped to the decision it builds, and each decision to its changes.

**Decisions** (the `## Goal` points of the board entry, plus the Added-after-Discussion entry):
- **G1:** the grants become a configured list. lym's template holds the defaults, and a hub's own layer adds grants without restating them.
- **G2:** ship defaults 1, 2, 3, 5 and 6, plus a grant that lets an orch post creel mail to every approved hub.
  - 1: the area-owned rc file, with prompt, `HISTFILE` and `PATH`, reading no host dot file.
  - 2: `/dev/tty`.
  - 3: the machine id written on the host at `area start`.
  - 5: `~/.ssh/config` and the `.pub` files.
  - 6: `PATH` from the execute rows, and `LYM_*` variables kept by name.
- **G3:** one broad tmux-tier test.
- **G4:** document the list and how a hub extends it in the area docs.
- **A1 (added after Discussion):** default 4 is left out, with no placeholder.

**Per change:**
- **C1** (`areaengine/config.go`: `GrantsKey`, `Config.Grants`, `ConfigPerNameMaps`, Guard category, grant check in `LoadConfig`, `HubConfig`; `configreg.go` `PerNameMaps`) → G1
- **C2** (`grants.go`: kinds, `checkGrant`, `ExpandGrantPath`, `GrantAccess`, `GrantsOf`, `KeptNames`) → G1 and G2
- **C3** (`template.yaml` defaults) → G2. Moving `git-config`, `git-config-dir`, `ssh-known-hosts`, `machine-record` and the creel root out of code is G1's "never a list in code".
- **C4** (`ruleset.go` and `geometry.go`: derived fields removed, `Geometry.Grants`, `SourceConfig`, `resolvePathGrants`, `hostInputs`) → G1
- **C5** (`configarea.go`: sparse switch write) → forced by G1. A full-template write would pin the template's grants in the hub file.
- **C6** (`start.go` `writeShellRC`; `grants.go` `ShellRC`/`ShellRCFile`; reed `shellStartLine`, `paneShellLine`, first pane in `serverSpawnArgv`; `env.go` `ShellRC` root) → G2, default 1
- **C7** (`start.go` `EnsureIdentity` before the geometry is gathered) → G2, default 3
- **C8** (`/dev/tty` grant; device exemption in `CheckWrites`) → G2, default 2. The exemption is forced by it.
- **C9** (ssh config and `*.pub` grants with glob resolution) → G2, default 5
- **C10** (`AreaPath`, `areaPathOf`, `Env` `Path`/`KeptNames`, LYM_ prefix keep removed) → G2, default 6
- **C11** (`creel-approved-hubs` connect on `{creel_root}`) → G2, the orch creel grant. This connect existed before as a derived rule and now sits in the list.
- **C12** (`init.go`: git config and machine record read rows dropped) → forced by C3/C4
- **C13** (`TestArea` step `APaneStartsFromTheAreasShellAndTakesTheGrantList`, `addHubGrant`, `LYM_UNLISTED`) → G3
- **C14** (survey test `env_keep` grant) → forced by C10
- **C15** (`docs/area-contract.md` grant-list section) → G4
- **C16** (`docs/research/README.md` and the survey preamble outcome) → forced by `PATTERN-research-preamble`
- **C17** (`pattern/PATTERN-closed-area.md`, `pattern/PATTERN-config-layers.md`, `docs/overview.md`) → forced, rule documents made stale
- **C18** (`areaengine/doc.go`, `areacli/doc.go`, `reedengine/doc.go` comments) → forced
- **C19** (reed and areaengine unit-test updates: `windowsize_test`, `lifecycle_test`, `attach_test`, `serverconfig_integration_test`, `ruleset_test`, `env_test`, `grants_test`) → forced by C4, C6 and C10

No change traces to nothing.

**Per decision:**
- G1: C1, C2, C3, C4 and C5
- G2:
  - default 1: C6, with the gap in F1 below
  - default 2: C8
  - default 3: C7
  - default 5: C9
  - default 6: C10
  - orch creel grant: C11
- G3: C13
- G4: C15
- A1: built. `template.yaml` has no Claude state entry and no placeholder.

**Findings:**

F1 — MEDIUM, class `scope`, `internal/reedengine/selvagepane.go:134`. Default 1 is only partly built: the Selvage pane in an area still starts the bare configured shell.
- `ensureSelvage` splits with `e.cfg.Shell` as an explicit `split-window` command (`selvagepane.go:134`, argv built at `selvagepane.go:203-208`).
- An explicit command bypasses the `default-command` pin, and `paneShellLine` is applied only at `spawnargv.go:33` and `windowsize.go:153`.
- So in an area that pane's bash reads the host `~/.bashrc`, which the area denies. It also gets no area prompt or `HISTFILE`.
- The goal's default 1 says the area's shell "never reads the host's dot files". The new `reedengine/doc.go` line 33 claims "every pane's shell, its first pane's included".
- Fix: route the Selvage split through `e.paneShellLine(e.cfg.Shell)` and correct the comment at `selvagepane.go:132`.

F2 — LOW, class `scope`, `internal/reedengine/windowsize.go:129-141`. Default 1 is built for bash alone.
- Under zsh or fish the area shell starts with `--no-rcs` / `--no-config`. It gets no rc file, so no `(area)` prompt and no `HISTFILE` under the hub's area directory.
- Its `PATH` still comes from the environment, which `Env` replaces, so only the prompt and history half is missing.
- The goal's default 1 names the prompt and `HISTFILE` for "the area's shell", with no limit to bash.
- `docs/area-contract.md` (diff 001, lines 25-31) states the bash-only behaviour, so this is a documented narrowing rather than a hidden one. It still builds less than the decision names.
- Fix: write the rc file in a form zsh can take as well (for example `ZDOTDIR` pointing at an area directory), or record the narrowing as a decision for the parent.

Tool calls:
1. Read `splitSelvagePaneAtBottomLocked` and grepped reed's bare `cfg.Shell` uses, to see whether the Selvage split passes the shell explicitly. The manifest showed the call site only, not its argv.
2. Read `lock.go`'s `ShellPath`, to rule out a second bare-shell pane path on Linux.

No throwaway repositories created.
