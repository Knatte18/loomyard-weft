```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the goal points of the decision record's board entry and its one `Added after Discussion` entry.

**Decisions (the Goal's points, plus the added entry)**

- **T1** — Python row `farm` block: programs `python3` and `uv`, a version pattern of `&lt;CPython&gt;+uv&lt;uv&gt;`, a program path, `uv-lock`, and the run settings `UV_OFFLINE`, `UV_PYTHON` via `{toolchain}` and `UV_CACHE_DIR` in `{temp}`. Any setting the server derives at run time is only one no placeholder can state, and the CPython's OS packages go in `system_packages`.
- **T2** — Toolchain kind `uv-python`:
  - named in `toolchainKindNames`, `hubToolchains`, `serverToolchains` and the `docs/languages.md` kinds table;
  - the hub reads `uv python find` resolved through `uv python dir`;
  - `hubToolchain` gains the extra files a kind carries, so the caller's `uv` goes into `bin`.
- **T3** — `farmlisten.State` records the toolchains the listener provisions and those the Hello holds, rewritten on each Hello. An attempt with neither runs locally before it sends, naming both versions and the way forward, or the missing `.venv`.
- **T4** — `listenerDrainCause` drains when the anchor's toolchain, read through `CallerToolchain`, differs from the provisioned one.
- **W1** — `uv-lock` kind in `dependencyKindNames` and the kinds table, registered in `dependencyLayouts`, `hubDependencyKinds` and `serverDependencyKinds`.
- **W2** — A TOML library in `go.mod`, a reader of `uv.lock` version 1, and marker evaluation for Linux, the hub's architecture and the toolchain's CPython.
- **W3** — Registry dependencies reachable over true edges.
- **W4** — A flat wheel directory with one marker per name and version, written after its wheels; `UV_FIND_LINKS` via `{root}`.
- **W5** — Wheel fetch checked against SHA-256, and the three-tag wheel filter.
- **W6** — `farmBar` keeps python tiers local, naming the reason, for a git source, an unsendable dependency, a lock version other than 1, or no readable `uv.lock`.
- **W7** — A tier1 farm test. The added entry drops it.
- **P1–P5** — `docs/python-hub.md`: the `.venv` and build step, the tiers, the farm with `lymfarm` and its bounds, the `docs/gate-farm.md` python content, and the python row named in the docs with a `docs/languages.md` pointer.
- **A1** — Added entry: drop the tier1 round-trip test and ship tier0 tests over a cut of a real `uv.lock`.

**Changes and what each traces to**

- `langtable` `languages.yaml` farm block → T1, W4. It also adds `UV_PYTHON_DOWNLOADS=never`, an offline setting inside the block T1 asks for. T1 lists what the settings hold without closing the list, so this is no finding.
- `langtable.go` kinds and `langtable_test.go` rows → T2, W1. The test's gate-facts row is forced by the new farm language.
- `farmlisten/language.go`:
  - `uvPythonToolchain`, `carriedFiles` and the change of `callerToolchain` to take every program → T2;
  - `anchorWayForward` → T3;
  - `ToolchainReader`, `localCause` and the `uv-lock` registry entry → W1, W6.
- `farmlisten/provision.go`:
  - `writeToolchainRoot` carrying the extra files → T2;
  - `ProbeContext` and Debug logging → forced by T4's per-minute recheck.
- `farmlisten` `uvlock.go` and `pymarker.go` → W2, W3, W4, W5.
- `farmlisten` `dependencies.go` (new parameters, `LocalCause`, `DependencySource.Toolchain` and `Cache`) → W1, W6.
- `farmlisten` `state.go`, `accept.go`, `run.go` → T3.
- `farmlisten/socket.go`, the listener admitting a toolchain the Hello holds → forced by T3. Otherwise a run T3 sends would be refused.
- `farmlisten/doc.go` and `export_test.go`, and the tests (`uvlock_test`, `state_test`, `provision_test`, `dependencies_test`) → forced by T2, T3 and W1–W5, and A1 (the recorded lock).
- `farmlisten/testdata/uvlock` → A1.
- `farmwire` `dependency.go`, `doc.go` and test → W1, W4.
- `farmserve` `python.go` and `language.go` registries → T2, W1.
- `farmserve` `trim.go` held-wheels item → forced by W1's cache walker and W4's marker semantics.
- `farmserve` `doc.go` → forced.
- `farmserve` test rows switched from `python` to `cobol` → forced, since python is now a farm language.
- `gatecli/farm.go`:
  - drain recheck and `listenerDrainCause` → T4;
  - `farmWheelDir` → W5 (where the fetch writes).
- `gatecli` `farmattempt.go` (`Toolchain` check, `toolchainStaysLocal` fallback, `Cache` and `Toolchain` passed through) → T3, W5.
- `gatecli` `farmchoice.go` and `run.go` (`worktreeToolchain`, `dependencyCause`, `unversionedToolchain`) → W6, T3.
- `gatecli` `farmroute.go` (`dependencyCause` in `farmBar`, the wiring in `runFarm`) → W6, T3.
- `gatecli` tests → forced.
- `gateslot/template.yaml` comment on `toolchains` → forced, since the comment named only go and dotnet.
- `lymdirs` constants → forced by W4 and W5.
- `pattern/PATTERN-sole-parsers.md` entry → forced by the new on-disk marker format.
- `go.mod` and `go.sum` → W2.
- `docs/python-hub.md` → P1–P5.
- `docs/gate-farm.md` → P4.
- `docs/languages.md` → T2, W1, P5.
- `docs/overview.md` → forced, since it listed the farm languages as Go or .NET.

**Each decision and the changes that build it**

- T1: built by `languages.yaml`. No server-derived setting exists (`farmserve/python.go` `settings` returns nil), and `system_packages: []` is declared.
- T2: built by `langtable.go`, `farmlisten/language.go` and `provision.go`, `farmserve/language.go` and `python.go`, and `docs/languages.md`.
- T3: built by `state.go`, `accept.go`, `run.go`, `farmattempt.go` and `socket.go`.
- T4: built by `gatecli/farm.go`.
- W1: built by `langtable.go`, `farmwire/dependency.go`, `farmlisten/language.go`, `farmserve/language.go` and `python.go`, and `docs/languages.md`.
- W2: built by `go.mod`, `uvlock.go` (`readUVLock`) and `pymarker.go`.
- W3: built by `uvlock.go` (`reachedPackages`). Whether following every extra counts as a "true edge" is a correctness question for the other lenses.
- W4: built by `farmwire/dependency.go`, `holdWheels` (marker written last) and `languages.yaml` (`UV_FIND_LINKS`).
- W5: built by `uvlock.go` (`fetchWheel`, `writeWhole`, `fittingWheel`).
- W6: built by `farmroute.go`, `farmchoice.go` and `uvlock.go` (`localCause`).
- W7: dropped by A1, and the diff adds no tier1 test, which matches.
- P1–P5: built by `docs/python-hub.md`, `docs/gate-farm.md` (python language, toolchain, wheels, what keeps a run local, the 32 MiB JUnit bound) and `docs/languages.md` (row block plus pointer). I did not check whether the build command matches the command the Sketch's D7 names, because the record does not quote D7's text.
- A1: built by `testdata/uvlock` and the tier0 `uvlock_test.go`.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built or dropped by the added entry.

Tool calls: none. I created no throwaway repository.
