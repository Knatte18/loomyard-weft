---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/farmwire/dependency.go#WheelHeldFile
    summary: "A farm counts a Python package version as held once its marker held/<name>/<version> exists, but the wheels that marker lists fit only the CPython of the run that sent them, so a later run on another CPython is sent none and its offline install fails on the farm as a failed tier."
    fix: "Make a Python package's held marker, and the farmwire.Dependency the hub names for it, specific to the farm target whose wheels it lists. One way is a marker path held/<normalized name>/<version>/cp<major><minor> (the machine is the hub's and the farm's alike). Change WheelHeldFile, wheelHeldFiles and isWheelHeldMarker in internal/farmwire/dependency.go to take and check that tag. Have uvLockDependencies.worktreeDependencies and archive in internal/farmlisten/uvlock.go name it (it is the cp tag fittingWheel already builds from farmTarget), and holdWheels write the marker at that path. Update the farmserve/doc.go and farmwire/doc.go marker sentences and the TestHeldFiles, TestIsDependencyFile, TestMissingDependencies and TestCacheItemsOfEachLanguage rows. Add one TestMissingDependencies row in which a package held for cp312 counts as missing for a cp313 request. Unverified: how the tag best travels in farmwire.Dependency, whether as a third path segment carried in Version or as a new field; the field needs a farmwire protocol review, so prefer the Version-carried form if WheelHeldFile's pythonVersionPattern is widened to admit it."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: handler
    location: internal/farmlisten/uvlock_test.go#TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks
    summary: "PATTERN-test-stand-ins is broken for uv's and CPython's output. The SHA-256 test writes a uv.lock and a wheel index's answers by hand. TestUVInstallOf hands uvPythonVersion invented `python --version` and `uv --version` texts. The recorded lock names no uv version, and no contract test checks it against a real `uv lock`."
    fix: "Choose one of two. (a) Accept the gap: leave the tests as they are and have the run's parent record why a stand-in for uv and the wheel index cannot be recorded or contract-tested on this machine. The parent's added entry dropped only the farm round-trip test; it says nothing of the stand-in rule. (b) Build what is missing. Record the outputs of `python --version` and `uv --version` from a real uv-managed CPython into internal/farmlisten/testdata, naming the source, date and versions, and read them in TestUVInstallOf in place of the literals. Write the SHA-256 test's lock as a cut of the recorded tree-sitter-analyzer lock. Add a contract test, in the tier that may run uv and reach the network, that runs `uv lock` on the recorded project's commit and compares what readUVLock and reachedPackages read with the recording. Name the writing uv's version in testdata/uvlock/README.md. Unverified: whether a wheel index stand-in can answer a SHA-256 mismatch from a recording at all, since a recorded index never serves bad bytes. If it cannot, (b) keeps the hand-written mismatch and the parent rules on that part alone."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/uvlock.go#reachedPackages
    summary: "reachedPackages follows the optional-dependencies of every reached package, registry packages included, though an install takes a registry package's extra only when an edge's extra key asks for it. This fetches and sends wheels no install uses, and can keep a tier local with a false cause from an unused extra's sdist-only or git package."
    fix: "Add an Extra []string field (toml extra) to uvEdge in internal/farmlisten/uvlock.go. In reachedPackages, follow a registry package's optional-dependencies groups only for the extras some followed edge names in extra. Enqueue a package again when an edge asks for an extra it has not yet followed. Keep following every optional and development group of the lock's own projects (source.project()) as now. Update the sentences that say every extra's edges are followed: farmlisten/doc.go (It follows every extra's and development group's edges too), the reachedPackages doc comment and docs/python-hub.md (the edges of every extra and development group included). Say there that a dependency's extras are followed as the lock's edges ask. Unverified: the recorded tree-sitter-analyzer cut holds no registry package's optional-dependencies, so a test row needs a recorded lock that does; per the rubric's test-economy rule such a row is optional."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmdoc.go:120
    summary: "The gatecli farm doc is stale after the diff. It still names the farm language as .NET under dotnet and Go under any other, its drain list lacks the anchor toolchain change, and its dependency paragraph names only go.sum and NuGet with none of the new reasons a run stays local."
    fix: "In internal/gatecli/farmdoc.go, change line 120 to say gate.scoper names the farm language through its row of the language table: Go, .NET or Python. Add to the drain sentences at lines 92-94 that the listener also drains once the hub's anchor worktree's toolchain resolves to another version than the one it provisions. Extend the dependency paragraph at lines 163-171 in three ways. Name a Python hub's registry packages of its uv.lock, whose wheels this machine fetches and checks against the lock's SHA-256. Say a tier stays local, naming why, for an unreadable uv.lock, a lock version other than 1, or a reached package from git or a URL or with no fitting wheel. Say an attempt whose worktree toolchain the farm neither holds nor is provisioned with runs here before it sends."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/python.go#heldWheelsItem
    summary: "A held-wheels item's last use is its marker's write time, which no run updates, so a trim evicts Python packages in the order they were sent rather than by least recent use."
    fix: "Touch the marker of each held Python package a run names, so its modification time records the use, as Go's build cache does for its files. One site is farmserve's missingDependencies, through os.Chtimes on each marker found held, or the step that grants the run. Then say in python.go's cacheItems comment and the farmserve/doc.go trim paragraph that last use is the latest run that named the package. Unverified: whether the grant path runs while a trim may run; a touch there must not race a trim's removal of the same marker."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/farmlisten/dependencies_test.go:147
    summary: "TestWorktreeDependencies_APythonHubWithNoUVLockIsRefused is a narrow test that TestWorktreeDependencies could hold as one row."
    fix: "Add a toolchainVersion string field to TestWorktreeDependencies's table and build the reader from it in the loop, where the no-version reader is built now. Move the no-uv.lock case in as a row with version 3.12.7+uv0.13.9, no files and wantErr the worktree holds no readable uv.lock. Then delete TestWorktreeDependencies_APythonHubWithNoUVLockIsRefused."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/farm_test.go:149
    summary: "The subtest AnAnchorToolchainTheListenerDidNotReadAtStart sits outside TestListenerDrainCause's table, though it differs from the rows only in the provisioned toolchain."
    fix: "Add a provisioned farmwire.Toolchain field to TestListenerDrainCause's table, set it to the current provisioned value on every row, and pass tt.provisioned in the loop. Move the subtest in as a row whose provisioned is unread, whose anchor is the python 3.12.7+uv0.13.9 toolchain, and whose want is which the listener did not read as it started. Then delete the separate t.Run."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatecli/farmroute_test.go:357
    summary: "TestFarmBar's python row sets no worktree root, so dependencyCause reads uv.lock from the test process's directory, internal/gatecli. The row passes only while that directory holds no uv.lock."
    fix: "Give the python row's execution a request root of t.TempDir(): add a root field to the table, or set it for that row in the loop, through testRequest's root field. Pin the cause it then produces, whose open error names the temp root's uv.lock. Check it by its stable part, the worktree holds no readable uv.lock, if the full path cannot sit in a literal."
---

### [BLOCKING] A held Python package's marker ignores the CPython its wheels fit

**Location:** `internal/farmwire/dependency.go#WheelHeldFile`, with `internal/farmlisten/uvlock.go#holdWheels` and `#archive`

**Issue:** `WheelHeldFile` keys a marker on the normalized name and version alone.
`missingDependencies` in `internal/farmserve/language.go` counts a dependency as held once every file `HeldFiles` names exists, and for `uv-lock` that is the marker alone.
`fittingWheel` picks only the wheels that fit the run's CPython, such as `cp312`, and `holdWheels` lists those in the marker.
A later run on another CPython, such as `cp313`, finds the marker and is sent nothing.
That run's interpreter is either a rebuilt anchor that drained the listener, or a worktree toolchain the Hello reports holding, which the new `socket.go` path admits.
Its offline `uv pip install` then finds no fitting wheel, the farm's `gate.build` fails, and the gate reads a failed tier instead of falling back to this machine.

### [BLOCKING] Hand-written stand-ins for uv, CPython and the wheel index

**Location:** `internal/farmlisten/uvlock_test.go#TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks`, `internal/farmlisten/provision_test.go#TestUVInstallOf`, `internal/farmlisten/testdata/uvlock/README.md`

**Issue:** PATTERN-test-stand-ins requires a stand-in for an outside thing to answer with recordings, never hand-written content.
A recording must name its source's version, and a contract test must compare it with the real thing.
These three break that:
- `TestArchiveRefusesAWheelWhoseSHA256IsNotTheLocks` writes a `uv.lock` by hand, and an `httptest` server answers with invented wheel bytes.
- `TestUVInstallOf` feeds `uvPythonVersion` invented `--version` texts.
- The recorded lock's README says the writing uv's version is unknown, and no test runs `uv lock` to check the recording.

The parent's added entry drops the farm round-trip test only.
Whether the same machine limits excuse these stand-ins is for the parent to rule.

### [MEDIUM] Every extra of every reached package is followed

**Location:** `internal/farmlisten/uvlock.go#reachedPackages`

**Issue:** The loop takes the edges of `OptionalDependencies` and `DevDependencies` from every reached package.
`uvEdge` does not parse the `extra` key through which a dependent asks for a registry package's extra.
So packages the build's `uv export` never installs are reached, fetched and sent into the farm's RAM root.
An unused extra that reaches an sdist-only or git package keeps the whole tier local with a cause that is false for the install.
The goal asks for registry dependencies reachable over true edges.

### [MEDIUM] gatecli's farm doc misdescribes the farm after this diff

**Location:** `internal/gatecli/farmdoc.go:120` (also lines 92–94 and 163–171)

**Issue:** Line 120 says the farm language is .NET under `dotnet` and Go under any other.
The drain sentences omit the new anchor-toolchain cause that `listenerDrainCause` adds.
The dependency paragraph names only Go's and .NET's lock files.
It names neither the uv.lock wheels nor the new local causes: an unsendable lock, and a worktree toolchain the farm neither holds nor was provisioned with.
The `lym gate farm listen` help text, `docs/gate-farm.md` and `docs/overview.md` were updated, so this package doc now disagrees with them.

### [LOW] A held-wheels item's last use never advances

**Location:** `internal/farmserve/python.go#heldWheelsItem`

**Issue:** `lastUse` is the marker's modification time.
uv reads the wheels in place, and `receiveDependencies` keeps a marker the cache already holds, so nothing records a use.
A trim therefore removes the packages sent longest ago, even ones every run uses, and they are fetched and sent again.

### [LOW] Narrow test beside TestWorktreeDependencies

**Location:** `internal/farmlisten/dependencies_test.go:147`

**Issue:** The separate test exists only to pass a versioned toolchain reader.
The table's loop builds a fixed reader with no version, and one more field would hold this case as a row.

### [LOW] Subtest outside TestListenerDrainCause's table

**Location:** `internal/gatecli/farm_test.go:149`

**Issue:** The subtest changes only the `provisioned` argument, which the table's loop passes as a fixed value.
A `provisioned` field would hold it as a row.

### [LOW] TestFarmBar's python row reads uv.lock from the package directory

**Location:** `internal/gatecli/farmroute_test.go:357`

**Issue:** The row's `testRequest` sets no root, so `farmlisten.LocalCause` reads `uv.lock` from the test's working directory.
The pinned message includes the relative `open uv.lock` error, so the row passes only while `internal/gatecli` holds no `uv.lock`.

## Rejected

- The `UV_PYTHON_DOWNLOADS=never` run setting goes beyond the four settings the goal names. It is an offline setting inside the farm block the goal asks for, and the goal does not close the list.
- `gatecli` passes the hub's wheel directory to every language's `DependencySource`. No code path branches on a language there; only the `uv-lock` kind reads the field.
- `holdWheels` reads back the marker it writes, to compare bytes before rewriting it. That is a writer checking its own output, not a second parser of the format `PATTERN-sole-parsers` lists.
- The scope lens found every change traced to a goal point or forced by one, and the tier1 round-trip test properly dropped by the added entry. This review adds no scope finding.
