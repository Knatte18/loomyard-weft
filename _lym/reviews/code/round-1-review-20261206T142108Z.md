---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/farmlisten/provision.go:97
    summary: The listener's once-a-minute anchor-toolchain recheck spawns the toolchain programs through runToolchain, which logs each spawn and end at Info; PATTERN-child-processes requires Debug for a spawn inside a polling probe.
    fix: "In internal/farmlisten/provision.go add an unexported context key type and an exported `func ProbeContext(ctx context.Context) context.Context` that marks ctx as a polling probe; make runToolchain log its spawn and end lines with logger.Debug when ctx carries that mark, and logger.Info otherwise. In internal/gatecli/farm.go's `draining` closure, call `farmlisten.CallerToolchain(farmlisten.ProbeContext(ctx), cfg.Languages, language, location.AnchorPath())` for the recheck, and leave the start-time read at Info."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: handler
    location: docs/python-hub.md:42
    summary: "The prose of docs/python-hub.md names tier config keys by their leaf (`shared_build: true`, `counter: pytest`, `results: junit`, `farm: false`), where PATTERN-config-key-names asks for each key in full."
    fix: "In docs/python-hub.md, name each key in full in the prose lines, outside the yaml blocks. Line 42: `gate.tiers.<tier>.shared_build` set to true. Line 80: `gate.tiers.<tier>.counter` pytest and `gate.tiers.<tier>.results` junit. Lines 94 and 112: `gate.tiers.<tier>.results` junit. Line 222: `gate.tiers.<tier>.farm` false on each Python tier. Leave the yaml examples as they are."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/farmwire/dependency.go#WheelHeldFile
    summary: A Python package's farm marker is keyed by name and version alone, while its fitting wheels depend on the CPython minor version; a farm holding a package's cp312 wheels reports it held to a cp313 run, whose offline install then fails on the farm.
    fix: "The answer key asks for one marker per held name and version, so the parent must choose. (a) Accept the gap and document it in docs/python-hub.md's farm bounds: after a change of the CPython minor version, a compiled package's wheels for the new version reach the farm only once its trim removes the old marker. (b) Key the held marker by target as well, such as `held/<name>/<version>/cp<XY>-<machine>`, carried in the Dependency the hub names. This departs from the recorded marker layout and needs the parent's record."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmlisten/uvlock_test.go
    summary: "No test pins that a fetched wheel whose SHA-256 is not the lock's is refused and leaves no file in the wheel root. A break would send a substituted wheel to the farm."
    fix: "Add one tier0 test to internal/farmlisten/uvlock_test.go. It serves two wheels from an httptest.Server, one whose bytes match the lock's sha256 and one that does not, and writes a uv.lock naming both under an editable project. It drives farmlisten.DependencySource{Language: \"python\", Languages: langtable.Shipped(), Dir: root, Toolchain: <reader of 3.12.7+uv0.13.9>, Cache: t.TempDir()}.Archive. Assert the mismatch error names the SHA-256, and that no wheel file or .part file is left under Cache. Unverified: whether an httptest server counts as a spawn under PATTERN-test-speed's tier0 rule. It starts no process, and the tierpurity scan bars exec, git and tmuxkit spawns only."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/uvlock.go:674
    summary: readLockedPackages reads uv.lock before it checks the toolchain version, so python named in gate.farm.toolchains on a hub with no uv.lock errors instead of naming no package, and farmDependencies logs a Warn on every farm-bound call.
    fix: "In readLockedPackages call toolchain() first, and return nil, nil when its Version is empty, before readUVLock. LocalCause reads only the hub's own language, which carries a version, so it keeps its refusals."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/pymarker.go:257
    summary: versionParts drops a pre-release suffix, so a 3.13.0rc1 toolchain reads as 3.13.0 and `python_full_version < '3.13'` evaluates false, though the python row's version_pattern admits rc, a and b toolchains.
    fix: "Make compareVersions order a pre-release below its release. Have versionParts also report whether the version carries an a, b or rc suffix, and in compareParts, when the release parts are equal and only the left side is a pre-release, return -1. Add a TestEvalMarker row: `python_full_version < '3.13'` with python 3.13.0rc1 is true."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/farmlisten/state.go#ToolchainCause
    summary: A state record with no provisioned key, written by a listener of an older lym build before it drains, makes ToolchainCause claim the listener read no toolchain in the anchor worktree, so every attempt stays local for a false reason.
    fix: "In State.ToolchainCause return \"\" when len(s.Provisioned) == 0, which leaves the toolchain for the farm to judge as before. Keep the anchor message for a provisioned entry of the language with an empty version. Add that case as a TestToolchainCause row."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/template.yaml:87
    summary: The farm.toolchains comment still says the languages are go or dotnet, though python is now a farm language.
    fix: "In internal/gateslot/template.yaml:87 change `the languages besides the hub's own, go or dotnet,` to `the farm languages besides the hub's own, such as go, dotnet or python,`. A python entry sends its CPython alone, with no wheels, so also change `a run is sent the dependencies the worktree's lock files name in each` to say a python entry sends none."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1157
    summary: The listener paragraph still says the farm is provisioned for the hub's language, Go or .NET; the diff adds Python lines below it and leaves this one wrong.
    fix: "In docs/overview.md:1157 change `Go or .NET as `gate.scoper` names it` to `Go, .NET or Python as `gate.scoper` names it`, and in the next line add the uv-managed CPython install to the distributions it sends."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:214
    summary: The gate.farm.toolchains paragraph says a run sends the dependencies of each such language that the worktree's lock files name, but python named there sends no wheels.
    fix: "In docs/gate-farm.md, after line 214, add the sentence: `A python entry sends its CPython alone, with no wheels.`"
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-sole-parsers.md
    summary: The wheel root's held marker is a new lym on-disk format, written by farmlisten's holdWheels and parsed by farmserve's heldWheelsItem, but it is not in the background's format list, which says a format another task adds joins it.
    fix: "Add a bullet under `## Formats and their sole parsers` in pattern/PATTERN-sole-parsers.md: `- A farm wheel root's held marker: `internal/farmserve`, through `heldWheelsItem`, with `internal/farmlisten`'s `holdWheels` its one writer.`"
  - id: F12
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: docs/gate-farm.md:186
    summary: The new python passage of docs/gate-farm.md describes python's farm toolchain and wheels without naming the language table's python row, which the answer key asks for wherever the docs describe python's settings.
    fix: "In docs/gate-farm.md:186, change `Under `gate.scoper` python it is` to `Under `gate.scoper` python, the language table's `python` row, it is`."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/farmchoice_test.go#TestFarmDependencies
    summary: Row APythonHubWithNoUVLockKeepsTheRunLocal adds nothing to TestWorktreeDependencies' row PythonWithNoUVLockIsRefused, since farmDependencies passes that error through unchanged.
    fix: Delete the row APythonHubWithNoUVLockKeepsTheRunLocal from TestFarmDependencies in internal/gatecli/farmchoice_test.go. TestWorktreeDependencies in internal/farmlisten/dependencies_test.go and the python row of TestFarmBar still pin the message and the bar.
  - id: F14
    severity: LOW
    class: decision
    origin: handler
    location: internal/gatecli/farm.go#farmWheelDir
    summary: The hub's fetched-wheel directory .lym/farm/wheels is never trimmed, so every wheel version a hub has ever sent stays on the hub machine.
    fix: "The answer key names no bound, so the parent must choose. (a) Accept the growth and say in docs/python-hub.md that `.lym/farm/wheels` keeps every fetched wheel until removed by hand. (b) Have a later task trim it."
  - id: F15
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/farm.go:284
    summary: "When the listener read no toolchain at start, the drain cause renders `not to the \"\" the listener provisions`."
    fix: "In listenerDrainCause, when provisioned.Version is empty, return the cause `the hub's anchor worktree now resolves its <language> toolchain to <version>, which the listener did not read as it started`. Keep the present message otherwise."
  - id: F16
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmlisten/dependencies.go:342
    summary: The DependencySource.Program comment still says go or dotnet.
    fix: "In internal/farmlisten/dependencies.go:342 change `the toolchain program: go or dotnet; empty means the language's program on PATH` to `the toolchain program that fetches dependencies; empty means the language's program on PATH, or none for a kind that fetches without one`."
  - id: F17
    severity: NIT
    class: consistency
    origin: lens:code-tests
    location: internal/farmlisten/uvlock_test.go#TestEvalMarker
    summary: Three rows of TestEvalMarker repeat what TestReachedWheels already catches through the recorded lock.
    fix: "Delete the rows `sys_platform == 'win32'`, `python_full_version >= '3.11' and python_full_version < '3.13'` on 3.12.7, and `python_full_version >= '3.10.2' and python_full_version < '3.11'` on 3.10.2 from TestEvalMarker. TestReachedWheels' 3.12 row and 3.10 row catch them: pywin32 not reached, networkx 3.6.1 on 3.12 and 3.4.2 on 3.10.12."
---

### [BLOCKING] Polling recheck of the anchor toolchain logs its spawns at Info

**Location:** internal/farmlisten/provision.go:97

**Issue:** The `draining` closure in `internal/gatecli/farm.go` now calls `farmlisten.CallerToolchain` once a minute for as long as the listener runs.
For uv-python each call starts four programs, and for Go one.
`runToolchain` logs every start and end with `logger.Info`.
`PATTERN-child-processes` says a spawn inside a polling probe logs at `Debug`.

### [BLOCKING] Python hub doc names tier keys by their leaf

**Location:** docs/python-hub.md:42

**Issue:** `PATTERN-config-key-names` asks a doc to name a config key in full, `<module>.<dotted path>`.
The prose of `docs/python-hub.md` writes `shared_build: true`, `counter: pytest`, `results: junit` and `farm: false` instead, at lines 42, 80, 94, 112 and 222.
`docs/gate-farm.md` already uses the same short form, but a written rule outranks a convention.

### [MEDIUM] A held wheel marker ignores the CPython the wheels fit

**Location:** internal/farmwire/dependency.go#WheelHeldFile

**Issue:** The farm counts a package as held once `held/<name>/<version>` exists.
`fittingWheel` picks a compiled package's wheels by the toolchain's `cpXY`.
Suppose the hub's CPython moves to a new minor version, or a held toolchain of another minor version runs.
The farm still reports the package held, so the new version's wheels never travel, and the offline install fails on the farm as a failed tier.
The answer key asks for a marker per held name and version, so a fix that changes the key needs the parent's ruling.

### [MEDIUM] No test pins the SHA-256 check on a fetched wheel

**Location:** internal/farmlisten/uvlock_test.go

**Issue:** `writeWhole` refuses content whose SHA-256 differs from the lock's, and it removes the partial file.
That check is what keeps a substituted wheel off the farm.
No test calls `fetchWheel`, `holdWheels`, `writeWhole` or the uv-lock `archive`.

### [LOW] An extra python language with no uv.lock errors instead of naming none

**Location:** internal/farmlisten/uvlock.go:674

**Issue:** The doc comment says a toolchain with no version names no package.
The code reads `uv.lock` first, so a Go hub that names python in `gate.farm.toolchains` gets an error and a Warn on every farm-bound call.

### [LOW] A pre-release CPython compares equal to its release

**Location:** internal/farmlisten/pymarker.go:257

**Issue:** `versionParts` stops at `rc1`, so `3.13.0rc1` reads as `3.13.0`, and a `< '3.13'` fork marker follows the wrong fork's edges.

### [LOW] A record from an older listener reads as an unread anchor

**Location:** internal/farmlisten/state.go#ToolchainCause

**Issue:** An older listener's record has no `provisioned` key.
`ToolchainCause` then reads it as a listener that read no toolchain, and the cause it names is false.

### [LOW] The template comment names go or dotnet alone

**Location:** internal/gateslot/template.yaml:87

**Issue:** python can now be named in `gate.farm.toolchains`, and a python entry sends no wheels.

### [LOW] The overview names Go or .NET as the provisioned languages

**Location:** docs/overview.md:1157

**Issue:** The sentence predates the python farm block, and the diff's new lines below it contradict it.

### [LOW] The gate.farm.toolchains paragraph promises dependencies for every extra language

**Location:** docs/gate-farm.md:214

**Issue:** python as an extra language sends its CPython alone, as `docs/python-hub.md` states, so this sentence is wrong for it.

### [LOW] The held marker format is missing from the sole-parsers list

**Location:** pattern/PATTERN-sole-parsers.md

**Issue:** The marker is a lym-written file that another binary parses, and the background asks for every format a task adds to join its list.

### [LOW] The python passage of gate-farm.md does not name the python row

**Location:** docs/gate-farm.md:186

**Issue:** The answer key asks for the language table's python row to be named wherever the docs describe python's settings.

### [LOW] The farmDependencies python row duplicates the farmlisten row

**Location:** internal/gatecli/farmchoice_test.go#TestFarmDependencies

**Issue:** The row asserts an error string that `farmDependencies` passes through unchanged, and the farmlisten test already pins it.

### [LOW] The hub's fetched-wheel directory grows without bound

**Location:** internal/gatecli/farm.go#farmWheelDir

**Issue:** `holdWheels` adds every wheel the hub ever sends to `.lym/farm/wheels`, and no step removes one.

### [NIT] The drain cause quotes an empty provisioned version

**Location:** internal/gatecli/farm.go:284

**Issue:** The message reads `not to the "" the listener provisions` when the listener started without a toolchain.

### [NIT] The DependencySource.Program comment names go or dotnet

**Location:** internal/farmlisten/dependencies.go:342

**Issue:** uv-python has no dependency program, and the comment does not say so.

### [NIT] TestEvalMarker rows repeat TestReachedWheels

**Location:** internal/farmlisten/uvlock_test.go#TestEvalMarker

**Issue:** The win32 marker and the two fork markers are already decided by TestReachedWheels' rows over the recorded lock.

## Rejected

- code-tests F2, no test of the held-toolchain admission in `serveClient`: a break refuses the run or names a toolchain the farm lacks. That gives a fallback or a refusal, not wrong code, lost data or a corrupted record, so it is not critical.
- code-tests F3, the trim's removal order is untested: a trim runs only while no run holds slots (`farmserve/doc.go`), so no run can read the marker mid-removal, and the order guards nothing critical.
- code-scope F2, `UV_PYTHON_DOWNLOADS=never`: the goal asks for run settings that make uv install offline with the sent toolchain, and this setting serves that. The goal does not list the settings exhaustively.
- code-scope F3, the JUnit 32 MiB line in `docs/gate-farm.md`: the answer key asks gate-farm.md for what keeps a run local, and this line states existing behaviour that sends a farm attempt back to this machine.
