```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input.

**Per function or branch: the case I ran, and the result**

- `uvInstallOf`:
  - a `.venv/bin/python` link into `installs/cpython-3.12.7…/bin/python3.12` gives the install root. Correct.
  - a system `/usr/bin/python3` gives an error with a way forward. Correct.
  - an interpreter sitting directly in `installs` (`rest == ""`) is refused. Correct.
  - an `EvalSymlinks` failure on either path is reported. Correct.
- `uvPythonVersion`: `"Python 3.12.7\n"` with `"uv 0.13.9 (…)"` gives `3.12.7+uv0.13.9`; empty input gives an error. Correct.
- `uvPythonToolchain.callerToolchain`: a failure of each of its four `runToolchain` calls is passed up. Correct.
- `carriedFiles`: uv missing from PATH gives an error. Correct.
- `writeToolchainRoot`, carried-file loop: when the install already holds `bin/uv` it is skipped, otherwise it is written after the tree; for go and dotnet `carriedFiles` returns nil. Correct.
- `ProbeContext` / `runToolchain`: a marked context logs at Debug, any other at Info. Correct.
- `markerTokens`:
  - `"sys_platform == 'win32"` (unclosed string) gives an error. Correct.
  - `not in`, `"a"`/`'a'` quoting, and operators matched longest first: correct.
- `markerParser` `or` / `and` / `atom`: `and` binds tighter than `or`, parentheses work, a short comparison and trailing tokens give errors. Correct.
- `compare`:
  - `'linux' in sys_platform` (literal on the left) and `platform_machine in 'x86_64 aarch64'`: correct.
  - an unknown variable such as `extra` holds.
  - a non-version variable compared with `&lt;` gives an error, so the lock read fails and the run stays local with a named reason.
- `compareVersions`:
  - `3.13.0rc1 &lt; 3.13` is true; `3.14.4 == 3.14.*` is true.
  - `3.12.7 ~= 3.10` is true; `3.12 == 3.12.0` is true.
  - All correct.
- `versionParts` / `isPreRelease`: `3.13.0rc1` gives `[3 13 0]` and pre-release; an empty string gives `[]`. Correct.
- `farmTargetOf`: `3.14.0rc1+uv0.13.9` gives 3.14; `"3"` gives an error. Correct.
- `hubMachine`: amd64 maps to x86_64 and arm64 to aarch64. Correct.
- `fittingWheel` / `pythonTagFits` / `platformTagFits`:
  - `cp36-abi3-manylinux…x86_64` on 3.12 fits; `cp310` with abi3 on 3.12 fits.
  - `cp3` (minor version missing) and a `musllinux` platform are refused.
  - a hash that is not sha256, or an empty URL, is refused.
  - a 6-field name with a build tag parses.
  - All correct.
- `reachedPackages`:
  - a lock with no project gives an error; the networkx fork is split by `edge.Version`; a git or URL source gives an error; a package with no fitting wheel gives an error. All correct.
  - It follows every optional-dependency group of every reached package. That is wrong: finding F-b.
- `readLockedPackages` / `readUVLock`: a toolchain read that fails gives an error naming why; a toolchain with no version gives nil; a missing lock, a parse failure and `version = 2` each give an error. Correct.
- `uvLockDependencies.worktreeDependencies` / `localCause`: correct.
- `uvLockDependencies.archive`:
  - nil `Toolchain` or empty `Cache` gives an error; a missing entry the lock lacks gives an error; markers go last. Correct.
  - The wheel set a marker lists depends on the target, but the farm keys "held" on name and version alone: finding F-a.
- `holdWheels`:
  - a marker whose listing is unchanged is left alone; a changed listing is rewritten.
  - a wheel already present is not hashed again; that is safe, since only `writeWhole` writes it.
  - Correct.
- `fetchWheel`: a non-200 answer gives an error; a hash mismatch gives an error and leaves no `.part` file. Correct.
- `writeWhole`: a copy error with a temp file gives a joined error and the temp file is removed; an empty sha256 is not checked. Correct.
- `State.ToolchainCause`:
  - a toolchain that is provisioned or held gives `""`; empty `Provisioned` gives `""`.
  - another version names both versions; an anchor with no version names what the anchor lacks.
  - All correct.
- `hold` / `drop`: `Held` is set from the Hello and cleared on drop. Correct.
- `serveClient` held-admit: a named toolchain that the farm holds and is not the provisioned one is not refused and not rewritten. Correct.
- `Run` record `Provisioned`: when the anchor read failed at start it holds an entry with no version, which `ToolchainCause` handles. Correct.
- `listenerDrainCause`:
  - an unread anchor drains nothing; an anchor read now when it was unread at start drains; another version drains; the same version does not.
  - Running the closure: the first recheck comes a minute after start, and a read error keeps the last value.
  - Correct.
- `worktreeTree.Toolchain`:
  - nil reader reads directly; an empty `listener.State` skips the check.
  - a `ReadState` error or no record passes; a cause gives `toolchainStaysLocal`.
  - Correct.
- `runFarmAttempt`: `errors.As(staysLocal)` gives a fallback carrying the cause; any other error gives the old fallback. Correct.
- `worktreeTree.Dependencies`: the hub language reads the cached toolchain; an extra language gets a toolchain with no version. Correct.
- `farmDependencies`, `worktreeToolchain` (once), `dependencyCause` (once), and the `farmBar` case placed last: correct.
- `unversionedToolchain` with an extra python language: it names no packages, so a dependency stream is never asked for. Correct.
- farmserve:
  - `heldWheelsItem` sums the sizes of the marker and its listed wheels; a listed wheel that is missing adds nothing. Correct.
  - `cacheItems` counts an unlisted stray wheel as its own item; a marker removed during the walk is skipped; a missing directory is tolerated by `fileItems`. Correct.
  - `removeItem` for `itemHeldWheels` removes the marker first and ignores parts already gone. Correct.
  - Last use is the marker's write time only: finding F-c.
- farmwire:
  - `NormalizePythonName("Typing_Extensions")` gives `typing-extensions`.
  - `WheelHeldFile` refuses `../a` and `1/../x`; `WheelFile` refuses `sub/x.whl` and a bare `.whl`.
  - `isWheelHeldMarker` refuses `held/Cffi/2.0.0`.
  - All correct.

**Findings**

- **F-a — BLOCKING, design — `internal/farmlisten/uvlock.go` `holdWheels` / `archive` (with `farmwire.WheelHeldFile` and farmserve `missingDependencies`).**
  - What's wrong: a farm counts a Python package version as held once its marker `held/&lt;name&gt;/&lt;version&gt;` exists. But the wheels that marker lists depend on the CPython of the run that sent it. A later run with another CPython (cpXY) then gets no wheels for that package.
  - Example: runs on 3.12 send a marker listing only the `cp312` wheels. The anchor is then rebuilt to 3.13, the listener drains and provisions again, or the farm admits a worktree whose toolchain its Hello holds (the new `held` path in `socket.go`). The farm reports the package held, nothing is sent, and the offline `uv pip install` finds no `cp313` wheel.
  - Result: `gate.build` fails on the farm, and that reads as a failed tier rather than a local fallback.
  - Evidence:
    - farmserve `language_test.go` diff row `APythonPackageWithItsMarkerIsHeld`: the marker alone counts as held.
    - `farmserve/language.go:214-228`: `missingDependencies` checks only `HeldFiles`, which is the marker.
    - `uvlock.go`: `fittingWheel` filters by `cp%d%d` of the target.
    - `farmwire/dependency.go`: `WheelHeldFile` keys on name and version only.
    - `farmserve/dependencies.go`: `receiveDependencies` keeps a file the cache already holds.
  - Fix direction: key the marker and the dependency on the target's tag set, or on the CPython minor version, or have the farm check that each listed wheel is present for the run's target.
- **F-b — MEDIUM, design — `internal/farmlisten/uvlock.go` `reachedPackages`.**
  - What's wrong: for every reached package, including registry ones, it follows the edges of all `optional-dependencies` and `dev-dependencies` groups.
  - Why it matters: uv.lock records the optional groups of registry packages too. A dependent asks for an extra through the edge's `extra = [...]` field, which `uvEdge` does not parse.
  - Consequences:
    - It reaches packages the install never takes, such as the heavy wheels of a third-party extra.
    - It fetches and sends them into the farm's RAM root.
    - It can keep a tier local with a false cause when an unused extra pulls in an sdist-only package or a git one.
  - The goal asks for registry dependencies reachable over true edges.
  - Evidence: the `uvlock.go` diff, the `for _, group := range slices.Concat(mapValues(pkg.OptionalDependencies), mapValues(pkg.DevDependencies))` loop and the `uvEdge` struct, which has no `Extra` field.
  - Fix direction: follow the optional groups an edge names in `extra`, plus the project's own groups.
- **F-c — LOW, design — `internal/farmserve/python.go` `heldWheelsItem` (`lastUse: marker.lastUse`).**
  - What's wrong: an item's last use is when its marker was written. Nothing updates it when a run uses the wheels: uv reads them in place, and `receiveDependencies` keeps a marker that already exists.
  - Result: a trim evicts Python packages in the order they were sent, not by least recent use, so packages in constant use are removed and sent again.
  - Evidence: the `python.go` diff, `cacheItems` doc ("whose last use is when the marker was written").

Tool calls:
1. `fileItems` in `farmserve/trim.go` and `missingDependencies` in `farmserve/language.go`, to confirm a missing directory is tolerated and that "held" means the marker alone. My context lacked their bodies.

No throwaway repositories created.
