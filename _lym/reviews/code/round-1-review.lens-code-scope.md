```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, mapping each change in the diff to the goal points of the decision record.

**Decisions.** The record has goal points only, under `## Goal`, and no `Added after Discussion` entries.
- **G1:** `lym` takes `lymfarm`'s role as `lym farm serve`, with the same behaviour, flags and limits.
- **G2:** pair, the update and install over SSH, and the setup script install and start `lym` in the distribution, as the farm user and never as root.
- **G3:** a farm that still holds `lymfarm` moves to `lym` at its next update, with no new operator step.
- **G4:** `cmd/lymfarm` and every build, install and doc step for it go away, and `docs/gate-farm.md` describes the farm as `lym` serving.

**Changes and the decision each traces to**
- **C1:** `cmd/lym/farm.go`, `cmd/lym/cloexec_{unix,windows}.go` and the `farmModeArgs`/`runFarm` dispatch in `cmd/lym/main.go`. This is the farm modes with `lymfarm`'s flags, limits and exit codes, moved into lym. Traces to **G1**.
- **C2:** `farmwire.FarmCommand` and the argv that uses it. That covers `farmserve/launch.go` `modeArgs`, `namespace_linux.go` `RunInit`, `restart_linux.go` `restartAs`, `update.go` `runProbeUntilStarted`, and `farm_command` in the start script in `gatecli/pair.go`. Traces to **G1**: the modes now sit under `lym farm`. The start-script side traces to **G2**.
- **C3:** `lymdirs.FarmServerName`, plus its uses in the `farmserve/update.go` swap target, the start script's `server=` in `gatecli/pair.go`, and `lymbin.InstallFarm`. The installed server becomes `<install>/lym`. Traces to **G2**.
- **C4:** `selfexec.LymBinary` replaces `selfexec.FarmBinary` in `gatecli/pair.go`, in `startFarmOverSSH` in `gatecli/farmssh.go` and in `runFarmListen` in `gatecli/farm.go`. The hub's pairing, start and update send its own lym. Traces to **G2**.
- **C5:** `farmModeArgs` accepts the bare `serve` and `--probe` forms. Traces to **G3**.
- **C6:** `cmd/lymfarm` deleted, along with `selfexec.FarmBinary`, `ResolveFarmBinary`, `FarmBinaryName`, `lymbin.BuildFarm`/`compileFarm`, and the `tools/deploy` farm program, `installPrograms` and `farmBinaryName`. Traces to **G4**.
- **C7:** the release drops `lymfarm`. That is `lymrelease` `Manifest`/`Parts`/`Machine`/`Holds`/`replaceLymfarm`, `farmwire.ReleasePartFarm`, `farmlisten/release.go` parts, and `tools/deploy/release.go` `lymfarmSHA256`. A signed release that installs `lymfarm` is an install step for it, so this traces to **G4**.
- **C8:** messages and refusals that named `lymfarm` now name lym. That is in `farmserve/update.go`, `connection.go`, `handoff.go` and `pairings.go`, `farmlisten/update.go`, `relay.go` and `state.go`, and the `gatecli/pair.go` and `farmssh.go` help text and refusals. These are forced by C1 and C6, since the old names would be wrong.
- **C9:** docs. `docs/gate-farm.md` traces to **G4**. The edits to `docs/overview.md`, `docs/languages.md`, `docs/sandbox-howto.md`, the package docs (`lymrelease`, `selfexec`, `farmlisten`, `farmwire`, `tools/deploy`, `lymbin`, `gatecli/farmdoc.go`) and the `PATTERN.md`, `PATTERN-cli-cobra`, `PATTERN-gate-farm` and `PATTERN-test-isolation` entries are forced by C1, C6 and C7, which make the old text stale.
- **C10:** test edits in `farmserve`, `farmlisten`, `gatecli`, `farmwire`, `lymrelease`, `selfexec` and `tools/deploy`, plus `farmkit`. These are forced by C1 to C7.

**Decisions and the changes that build them**
- **G1:** C1 and C2.
- **G2:** C2 (start script), C3 and C4. The setup script installs no binary and needs no change.
- **G3:** C5, together with C3's swap path. Whether the path is correct is outside this lens.
- **G4:** C6, C7 and C9 (`docs/gate-farm.md`). I found no build, install or doc step for `lymfarm` left. What remains is names kept on purpose (the farm user, `/var/lib/lymfarm`, locks, `lymfarm.previous`, `lymfarm-bin`, the bootstrap request), test data (`gatecli/targetlist_test.go:36`) and dated research reports under `docs/research/`.

**Findings:** none. Every change traces to a goal point or is an edit one of them forces, and every goal point has a change that builds it.

Tool calls: none. I made no throwaway repository.
