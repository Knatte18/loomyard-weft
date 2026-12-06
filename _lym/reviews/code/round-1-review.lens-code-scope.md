```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points and the Added-after-Discussion entry, and checked that each decision is built.

**Decisions and the changes that build them**
- **T1, the python row's farm block** (programs, version_pattern, program_path, uv-lock, run_settings with UV_OFFLINE, UV_PYTHON and UV_CACHE_DIR, system_packages, a server entry that derives nothing at run time). Built by the `languages.yaml` farm block, by `farmserve/python.go`'s `uvPythonToolchain.settings` returning nil, and by the `langtable_test` rows.
- **T2, the uv-python kind.** Built by:
  - `toolchainKindNames` and `ToolchainUVPython` in `langtable.go`;
  - the `hubToolchains` and `serverToolchains` entries;
  - `uvPythonToolchain.callerToolchain`, `uvInstallOf` and `uvPythonVersion` (`uv python find` resolved through `uv python dir`);
  - `carriedFiles` on `hubToolchain` and its use in `writeToolchainRoot`;
  - the `docs/languages.md` farm toolchain line.
- **T3, Provisioned and Held in `State`, and the local fallback.** Built by:
  - `State.Provisioned` (set in `run.go`) and `State.Held` (set in `hold`, cleared in `drop`);
  - `State.ToolchainCause` and `anchorWayForward`, which names the `.venv` for python;
  - `worktreeTree.Toolchain`, the `toolchainStaysLocal` fallback in `runFarmAttempt`, and the held-toolchain admission in `socket.go`.
- **T4, `listenerDrainCause` on an anchor version change.** Built by the new cases in `listenerDrainCause`, the `CallerToolchain` reread of `AnchorPath()` in `runFarmListen`, `anchorToolchainRecheck`, `ProbeContext`, the help text, and the `farmdoc.go` line.
- **W1, the uv-lock kind and its registries.** Built by:
  - `dependencyKindNames` and `DependenciesUVLock`;
  - the `dependencyLayouts` entry (`wheelHeldFiles`, `isWheelRootFile`, `isWheelHeldMarker`);
  - the `hubDependencyKinds` entry (`uvLockDependencies`);
  - the `serverDependencyKinds` entry (`cacheItems`, `markUsed`, `ownSharedWheels`, the `itemHeldWheels` trim kind);
  - the `docs/languages.md` farm dependencies line.
- **W2, the TOML library, the version-1 reader and the markers.** Built by go.mod and go.sum (BurntSushi/toml), `readUVLock` with `uvLockVersion`, `pymarker.go` and `farmTargetOf`/`hubMachine`.
- **W3, registry dependencies over true edges.** Built by `reachedPackages`.
- **W4, the flat wheel directory, markers written after wheels, and UV_FIND_LINKS.** Built by `WheelDir`, `WheelHeldFile`, `holdWheels` (marker written last), the archive putting markers last, and `UV_FIND_LINKS={root}/pythonwheels/wheels`. The marker is per name, version and CPython tag, which refines "per held name and version" without contradicting it.
- **W5, the sha256-checked fetch and the three-tag filter.** Built by `fetchWheel`/`writeWhole`, `fittingWheel`, `pythonTagFits` and `platformTagFits`.
- **W6, `farmBar` keeping python local.** Built by `LocalCause`, `localCause` on each kind, `execution.dependencyCause` in the `farmBar` case, and the `TestFarmBar` no-uv.lock row.
- **W7, the tier1 farm test.** The Added entry drops it, and the diff adds none.
- **A1, tier0 tests over a cut of a real uv.lock.** Built by `testdata/uvlock` with its README, `TestReachedWheels` and `TestEvalMarker`.
- **P, `docs/python-hub.md` and the doc updates.** Built by:
  - `docs/python-hub.md`: the `.venv` build with `--relocatable` and `--no-emit-project`, `pythonpath`, the tiers with pytest/junit/`shared_build`, the farm with `lymfarm`, the uv-managed CPython, the anchor `.venv`, `uv.lock`, the glibc bound, the 32 MiB JUnit bound and the local causes;
  - the scoper, red-first, gate-key, `refuse_raw`, skills and `deny_python` sections, which belong to "set up a python hub, its gate, red-first";
  - the `docs/gate-farm.md` python paragraphs and the `docs/languages.md` row example and pointer.
- **Delivers, python named in `gate.farm.toolchains`.** Built by the template.yaml toolchains comment, the overview and gate-farm "python entry sends its CPython alone" lines, and `unversionedToolchain`.

**Changes and the decision each traces to**
- Forced by T3 and W6:
  - the `ToolchainReader` type, the new `WorktreeDependencies` signature, and the `DependencySource.Toolchain`/`Cache`/`Program` doc;
  - the once-per-call caches in `execution` (`run.go`);
  - the extra fields on `worktreeTree`.
- Forced by W5: `lymdirs.FarmFetchedWheelsDirName` and `farmWheelDir` for the hub-side fetch cache, and `FarmPythonWheelsDirName` for the farm-side root.
- Forced because python became a farm language: the farmserve tests that swap the "python" unsupported-language rows to "cobol".
- Forced by the new on-disk marker format and the repo's PATTERN rule: the `PATTERN-sole-parsers` entry.
- Forced docs: the `doc.go` updates in farmlisten, farmserve and farmwire, `farmdoc.go`, and `overview.md`.
- Traced to T1: `UV_PYTHON_DOWNLOADS=never` serves the offline run with the sent toolchain, so it is no added scope.
- Traced to P: the `docs/gate-farm.md` change of "So does a tier with `gate.tiers.&lt;tier&gt;.results` junit…" sits next to the asked-for 32 MiB JUnit line.
- Traced to no goal point: the `docs/gate-farm.md` change at diff line 44 (finding 1).

**Findings**
1. **NIT · scope · `docs/gate-farm.md:225`** (the "whatever `beam.gate_host` and a tier's…" line). The diff rewrites an existing upkeep sentence from "a tier's `farm: false`" to "a tier's `gate.tiers.&lt;tier&gt;.farm`". That sentence has nothing to do with Python, the toolchain or wheels, so no goal point asks for it. The focus asks the doc changes to add nothing beyond what the goal lists, and commit be0dfe6f9 gives only key-naming style as the reason. Evidence: `.lym/burler/review-1949334893/diff/001-docs.diff:43-44`. Fix: drop the hunk, or keep it as harmless key-name hygiene if the handler rules it forced by PATTERN-config-key-names.

Every goal point has a change that builds it.

Tool calls: none. I created no throwaway repository.
