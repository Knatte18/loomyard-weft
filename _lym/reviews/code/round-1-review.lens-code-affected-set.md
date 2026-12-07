```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change: the affected set, and whether the diff covers it**

- **The area's grants move from code into `area.grants`** (`Geometry` fields removed, `hostGeometry`/`hostGeometryOf` signatures changed).
  - Covered: callers `inside.go`, `measure.go`, `show.go`, `start.go`, and `init.go` (read rows dropped).
  - Covered: tests `ruleset_test.go`, `area_test.go`, `survey_linux_test.go`.
  - Covered: docs `docs/area-contract.md`, `internal/areaengine/doc.go`, `internal/areacli/doc.go`, the `docs/overview.md` tree line, `pattern/PATTERN-closed-area.md`, `pattern/PATTERN-config-layers.md`.
  - Not covered: the `docs/overview.md` paragraph on the area, lines 1099–1106.
- **Creel-root connect moves from a derived rule to a default grant.**
  - Covered: the `Ruleset` doc, `ruleset_test`, and the contract-order test.
  - `show.go` `hubs_outside_creel_root` and the `areacli/doc.go:18` "granted creel root" wording still hold under the default grant.
- **Shell start line** (`paneShellLine`, `shellOptionArgvs` signature).
  - Covered: `serverSpawnArgv`, `pinGeometryOptionsLocked`, `attach_test`, `serverconfig_integration_test`, `windowsize_test`, `lifecycle_test`, `reedengine/doc.go`.
  - Not covered: the Selvage pane's `split-window`, which passes `e.cfg.Shell` bare (`selvagepane.go:132-134`).
  - Not covered: the overview text at line 1105.
- **The environment keeps `LYM_` variables by name.**
  - Covered: `env_test`, the `area_test` secret names, the survey's `env_keep` grant, `areaengine/doc.go`.
  - Not covered: `LYM_REED_TMUX_CONF`. The reed template's `tmux_conf` line reads it, and that line tells the operator to set it in the shell profile; no default grant keeps it.
- **`writeSwitch` now writes the file sparse.**
  - Covered: `configarea.go` doc and the `areacli/doc.go` text. No test asserts the old full-template write (grep found none).
- **`configreg` gains `PerNameMaps` for the area module.** Covered by `ConfigSpec`.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Commit messages:** no `Pattern-Departure:` or `Loosened-Check:` trailers. The `Root-Cause:` trailer is outside this lens.

**Findings**

1. **MEDIUM, `design`.** `internal/reedengine/selvagepane.go:132-134`: in a closed area, the Selvage pane still starts the configured shell bare.
   The diff moved new-session's first pane to `paneShellLine` (`spawnargv.go:33`) and the default-command pin to the area rc file (`windowsize.go`).
   But `splitSelvagePaneAtBottomLocked(live, e.cfg.Shell)` passes the shell as an explicit `split-window` command (`selvagepane.go:203-207`), which bypasses `default-command`.
   So Selvage's interactive bash in an area reads the host `~/.bashrc` and is denied. This is the very denial the entry's default 1 removes for "every pane".
   The comment on line 132, "the same command new-session uses for the session's first pane", is now false.
   Fix: pass `e.paneShellLine(e.cfg.Shell)` and update the comment.
2. **MEDIUM, `consistency`.** `docs/overview.md:1099-1106` still describes the old area.
   It says lym "derives … read on `~/.ssh/known_hosts`", which is now a default grant of `area.grants`.
   It also says "a pane's shell inside starts with its flag that skips the startup file", while bash now starts from the area's rc file with `--rcfile`.
   The paragraph never mentions the grant list. The diff updated only this file's tree line (424).
3. **LOW, `consistency`.** `internal/reedengine/template_posix.yaml:12` and `template_windows.yaml:12`: `reed.tmux_conf` resolves `${env:LYM_REED_TMUX_CONF:-}`.
   The template tells the operator to "set LYM_REED_TMUX_CONF in the shell profile".
   `Env` now keeps only the `LYM_` names an `env_keep` grant lists, and the defaults keep only `LYM_LOG_LEVEL` and `LYM_TRACE`.
   So the variable is silently dropped for an area hub's server boot, and neither the template line nor `docs/area-contract.md` says so.
   Evidence: `internal/areaengine/env.go` `keepsInArea`, and `template.yaml` `lym-variables`.
   Fix: say in the template or the contract that an area hub keeps the variable only through an `env_keep` grant, or add it to the default grant.

**Tool calls**
- grep of docs, doc.go files and pattern/ for the area's stale wording: my context held only the diff's own doc hunks.
- grep of reed pane spawns that pass an explicit shell, and of switch-write tests: the manifest held only line 132 of the Selvage split, not its argv.
- read of `docs/overview.md:1094-1110` and grep of LYM_ env docs: to confirm the stale overview paragraph.
- grep of `LYM_REED_TMUX_CONF` in the reed templates and `docs/area-contract.md`: to find what reads the variable now dropped.

I created no throwaway repositories.
