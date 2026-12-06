```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal points and the Added-after-Discussion entry of `_lym/discussion/decision-record.md`.

**Decisions and the changes that build them**

- **T1: farm block for the python row** (programs, `version_pattern`, `program_path`, `uv-lock`, the `UV_*` run settings, `system_packages`).
  - Built by C1: `internal/langtable/languages.yaml` python `farm` block, and the `langtable_test` updates.
  - The block also adds `UV_PYTHON_DOWNLOADS=never`, which T1 does not list (see F2).
- **T2: `uv-python` toolchain kind.** Covers `toolchainKindNames`, the two registries, the `docs/languages.md` line, the hub-side `uv python find` / `uv python dir` resolution, and `carriedFiles` sending the caller's `uv` into the install's `bin`.
  - Built by C2: `langtable.go` kind, `farmlisten/language.go` `uvPythonToolchain` and `carriedFiles`, `provision.go` `writeToolchainRoot`, `farmserve/python.go` `uvPythonToolchain`, the `farmserve/language.go` entry, the `docs/languages.md` row, and the `provision_test` additions.
- **T3: provisioned and held toolchains in `farmlisten.State`.** Rewritten on each hello; an attempt runs locally naming both versions and the way forward, or the missing `.venv`.
  - Built by C3: `state.go` `Provisioned`, `Held` and `ToolchainCause`; `accept.go` `hold`/`drop`; `run.go` `Provisioned`; `anchorWayForward`; the gatecli `worktreeTree.Toolchain` and `runFarmAttempt` fallback; `state_test`.
  - Forced by C3: the `socket.go` run-start check now admits a toolchain the farm's Hello holds, so an attempt C3 sends is not refused at the listener.
- **T4: `listenerDrainCause` drains on a different anchor toolchain.**
  - Built by C4: `gatecli/farm.go` anchor recheck, `anchorToolchainRecheck`, `listenerDrainCause` and the new `farm_test` rows.
- **W1: `uv-lock` dependency kind and its registries.**
  - Built by C5: `langtable.go` kind, `farmwire/dependency.go` layout, `uvLockDependencies` in `farmlisten`, `farmserve/python.go` cache walker, `docs/languages.md` row.
  - Forced by C5: the `farmserve/trim.go` `itemHeldWheels` kind and its test, and `cobol` replacing `python` as the "language the farm does not run" in the farmserve tests.
- **W2: TOML library, the version-1 uv.lock reader, and marker evaluation.**
  - Built by C6: `go.mod`/`go.sum`, `uvlock.go` `readUVLock`, `pymarker.go`, `uvlock_test.go`, and the testdata lock with its README.
- **W3: registry dependencies reached over true edges.**
  - Built by C6: `reachedPackages`.
- **W4: flat wheel directory, marker after wheels, `UV_FIND_LINKS` through `{root}`.**
  - Built by C5 and C6 (`holdWheels`, `archive` with markers last), C1 (`UV_FIND_LINKS`), and `lymdirs.FarmPythonWheelsDirName`.
- **W5: wheel fetch checked against sha256, and the three-tag filter.**
  - Built by C6: `fetchWheel`, `writeWhole` and `fittingWheel`.
  - Forced by C6: `lymdirs.FarmFetchedWheelsDirName`, `gatecli` `farmWheelDir`, and `DependencySource.Toolchain` and `Cache`.
- **W6: `farmBar` keeps python local for a git source, an unsendable dependency, a lock version other than 1, or no uv.lock.**
  - Built by C7: `LocalCause` and `localCause` on every kind, `execution.dependencyCause` and `worktreeToolchain`, the `farmBar` case, the `run.go` `sync.Once` fields, and the `farmroute_test`, `farmchoice_test` and `dependencies_test` rows.
  - Forced by C7: the `WorktreeDependencies` signature change and `unversionedToolchain` in `farmchoice.go` and `farmattempt.go`.
- **W7: tier1 farm test.**
  - Dropped by the Added-after-Discussion entry. No change adds it, which is correct.
- **P1: `docs/python-hub.md`.** Covers the `.venv` and build command, pytest `pythonpath`, the tiers, the farm with `lymfarm`, the uv-managed CPython, the anchor `.venv`, `uv.lock`, the glibc bound, the 32 MiB JUnit bound, and what keeps a run local.
  - Built by C8: `docs/python-hub.md` covers every item.
  - Its scoper, red-first, gate-key, `refuse_raw`, skills and `deny_python` sections trace to "set up a python hub, its gate, red-first" and D5's documented setup.
- **P2: `docs/gate-farm.md` python language, toolchain, wheel dependencies and what keeps a run local.**
  - Built by C8: the `gate-farm.md` additions.
  - That file also gains a JUnit 32 MiB line (see F3).
- **P3: the python row named wherever the docs describe python's settings, plus a `docs/languages.md` line pointing to `python-hub.md`.**
  - Built by C8: `languages.md` names the python row and links `python-hub.md`, and `python-hub.md` names the row.
  - `gate-farm.md`'s new python passage does not name the row (see F1).
- **Delivers: `gate.farm.toolchains` may name python.**
  - Built by C1: `FarmLanguages` now includes python.
  - Forced by C1: `docs/overview.md` lines, and the farmserve and farmwire `doc.go` updates.
- **Added-after-Discussion: drop the round-trip test and ship tier0 tests over a cut of a real uv.lock.**
  - Built by `uvlock_test.go` and `testdata/uvlock/`.

Changes that trace to no decision: none, apart from the two small items in F2 and F3.

No commit in the range carries a `Pattern-Departure:` trailer.

**Findings**

- **F1** (LOW, scope), `docs/gate-farm.md:186` (diff 001, lines 9–27): the new python passage describes python's toolchain, wheels and run-local reasons without naming the language table's python row. P3 asks for the row to be named wherever the docs describe python's settings. Evidence: 001-docs.diff lines 9–27 hold no mention of the `python` row or `internal/langtable/languages.yaml`.
- **F2** (NIT, scope), `internal/langtable/languages.yaml:160`: `UV_PYTHON_DOWNLOADS=never` is a run setting T1 does not list (T1 lists `UV_OFFLINE`, `UV_PYTHON` and `UV_CACHE_DIR`; W4 adds `UV_FIND_LINKS`). It serves the offline install, but no decision names it. Evidence: 010-langtable.diff line 101; the Toolchain section of the decision record.
- **F3** (NIT, scope), `docs/gate-farm.md:231`: the added line "A JUnit file over 32 MiB leaves the farm attempt with no verdict…" covers every `results: junit` tier. P2 asks for no such line; P1 places the JUnit bound in `python-hub.md`, which carries it. The line is harmless, since it states existing behaviour recorded at `internal/gatecli/doc.go:581`. Evidence: 001-docs.diff line 35.

Tool calls: none. Throwaway repositories created: none.
