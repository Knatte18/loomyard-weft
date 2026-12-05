---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D3
    summary: A pytest tier must read a JUnit file the gate puts in a local temp directory, and no decision says how a farm run's file comes back, so pytest tiers either never farm (D6 and D7 dead) or fail on the farm as having no XML file
    fix: "In D3 or D6, decide the farm route of a `results: junit` tier and state it with its bound. Either (a) the farm run writes the JUnit file at a path inside the run's directory that the gate renders for the farm, and the farm's run result carries that file back to the hub, where the counter reads it as it does a local one; name the `farmwire` result change this needs and the bound on the file's size. Or (b) a `results: junit` tier is kept local by `farmBar`, as a vstest tier with a results file is today, and D6, D7, the farm acceptance criterion and D8's farm lines are dropped or deferred as a board note. Update the farm acceptance criterion to match the choice. Evidence: `internal/gatecli/farmroute.go:180-181` keeps a vstest tier with a results file local because the farm would keep the file; the results directory is made on this machine in `internal/gatecli/tierrun.go:807-812`."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D4
    summary: "pytest exits 2 on any collection error, so D4's \"an import error of a named test's file counts as red\" and its \"exit 2 is neither red nor green\" contradict each other, and the commonest Python bug test (one importing a symbol the fix adds) never counts red"
    fix: "In D4, make red-first put `--continue-on-collection-errors` among the words the gate adds to `{args}` beside `--junit-xml`, so a collection error ends at exit 1 with an error testcase in the XML, and judge red from the XML before the exit code; keep exit 2, 3 and 4 with no judged test as the failure bullet. Add to Constraints the pinned fact: pytest raises `Interrupted(\"N errors during collection\")` and exits 2 (`ExitCode.INTERRUPTED`) on a collection error unless `--continue-on-collection-errors` is given, read in pytest 9.1.1's `_pytest/main.py` (the `pytest_collection` and `wrap_session` paths), and the JUnit plugin records it as an `error` with message `collection failure` (`_pytest/junitxml.py`). Keep the red-first tier1 acceptance row's import-error case, now with the exit it expects."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D4
    summary: "D4 keeps the head's text of every changed .py file that only tests import, which in a library hub includes the source module the fix changes, so the fix runs on the base and red-first refuses a real bug fix; the Bound and the D4 acceptance row both assume only test helpers are kept"
    fix: "In D4, replace the third kind of kept file with one that tells helpers from source by place, not by importers: a changed non-test `.py` file keeps the head's text only when it lies in a directory that holds a test file or a `conftest.py`, or below one; every other changed `.py` file keeps the base's text. Rewrite the Bound's last sentence to the case this rule misses (a source module that lives among the tests) and keep the D4 acceptance row's `a helper only tests import kept ... while a changed source module is not`, with the source module imported only by a test file."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D4
    summary: The checkout keeps only .py files, so a test that reads new data, or a run that changes pytest's settings in pyproject.toml, fails on the base for a reason other than the bug and counts red, a false red that passes the guard with no stated bound
    fix: "In D4, keep the head's text of every changed file, of any extension, under a directory that holds a test file or a `conftest.py`, as dotnet keeps every changed file of a test project (`internal/gatecli/redfirstdotnet.go#keepHeadProjectFiles`); and state what red-first does when the diff changes a file pytest reads its settings from (`pyproject.toml`, `pytest.ini`, `setup.cfg`, `tox.ini`): either keep the head's text of that file, with the bound that its other tables then come from the head, or make the run unjudged naming the file. Add the chosen case as a row of the D4 tier1 red-first acceptance criterion."
  - id: F5
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D4
    summary: Red-first runs its tiers with the checkout as root, and a shared_build tier then runs gate.build there, so D5's uv build rebuilds the worktree's .venv through D4's link, can need the network, and no decision stops it
    fix: "In D4, state that red-first's tier runs under the python row skip the shared build, the linked `.venv` standing in for it, and make that a field of D1's scoper row (red-first runs the shared build: true for dotnet, false for python) so no branch names a language. Evidence: `internal/gatecli/run.go:129-130` sets the request root to the checkout, and `internal/gatecli/run.go:649-650` runs the build before a `shared_build` tier. Add to the D4 tier1 acceptance row that the worktree's `.venv` is unchanged after red-first."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 counts every lock package with no sendable wheel as keeping the run local, so a lock holding a Windows-only package such as pywin32, an sdist-only package, or a second version under fork markers keeps ordinary hubs off the farm"
    fix: "In D7, read each lock package's markers as the lock records them for the dependency edges that reach it, and leave out of the dependency set every package version whose markers exclude Linux on the hub's architecture or the toolchain's Python version, since the farm's install from the export would skip it too; only a package the farm's install needs and that has no sendable wheel keeps the run local. State the bound for an sdist-only package the install needs. Add rows for a Windows-only package and a fork-marked second version to the D7 tier0 acceptance criterion. Unverified: the exact `uv.lock` keys that hold the markers (`resolution-markers`, the `marker` of a dependency entry), which the writer pins from a recorded lock."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D7
    summary: "D7's wheel filter calls abi3 a Python tag, but abi3 is an ABI tag, so a cp39-abi3 wheel fails the filter on a cp312 toolchain and common packages such as cryptography keep the run local"
    fix: "In D7, state the filter by the wheel name's three tags: a Python tag that is generic (`py3`, `py2.py3`) or `cpXY` equal to the toolchain's, or a `cpNM` at or below the toolchain's version when the ABI tag is `abi3`; an ABI tag of `none`, `abi3` or the toolchain's `cpXY`; and a platform tag of `any` or a Linux tag of the hub machine's architecture. Add an abi3 wheel row to the D7 tier0 acceptance criterion."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 resolves the interpreter in the worktree, but the listener resolves its toolchain once, at its start, in the anchor path, and on failure sends runs with no toolchain, so the farm's own Python runs them instead of D6's keep-local rule"
    fix: "In D6, name where the toolchain is resolved (the listener's anchor path, at its start, as `internal/gatecli/farm.go:139-144` does today) and what it reads there, and state that a python-language hub whose listener holds no python toolchain keeps its Python tier runs on this machine through a `farmBar` case naming that reason, instead of the listener's present fallback to a toolchain with no version. Add that case to the D6 tier0 acceptance criterion."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D2
    summary: Suffix resolution runs over the head's scan, so a deleted or renamed module names no file and its untouched importers are not selected, a miss the stated Bound does not cover
    fix: "In D2, resolve imports against the head's scan joined with the paths the diff deletes or renames away, so an importer of a deleted path enters the closure; add a deleted-module row to the D2 tier0 acceptance criterion. If the writer keeps the miss instead, name it in the Bound."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#Constraints
    summary: "The uv and venv facts D5, D6 and D7 rest on are stated without an observed result: what `uv python find` prints with a .venv and where its symlinks lead, that a copied .venv still runs, that a uv-managed CPython runs after being moved to the farm, and that `uv export` leaves the project out"
    fix: "In Constraints, record for each fact the command run and its observed output, or the uv documentation sentence that states it: `uv python find` in a directory holding a uv-made `.venv`, and the `readlink -f` of its result against `uv python dir`; `uv export --frozen --no-emit-project --format requirements-txt` and whether its output holds the project; `uv venv` then `uv pip install -r` of that export with `UV_OFFLINE=1` and `UV_FIND_LINKS` naming a flat wheel directory; a `.venv` copied to another directory running `.venv/bin/python -m pytest`; and uv's statement that its managed Python builds are relocatable. Name `--no-emit-project` in D7's documented build. Unverified: whether the hub's `shuttle.deny_python` lets the writer run uv's commands."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D4
    summary: "A changed conftest.py that imports a name only the head defines makes pytest exit 4 with no XML, so red-first fails instead of counting red, a case no bound names"
    fix: "In D4's Bound, state that a changed `conftest.py` importing a name only the head defines ends at exit 4 (`ConftestImportFailure` mapped to `ExitCode.USAGE_ERROR` in pytest 9.1.1's `_pytest/config/__init__.py`) with no XML, and that red-first then fails naming exit 4; pin that fact in Constraints beside F2's."
  - id: F12
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 gives the python language two programs on PATH while the language seam holds one per language, and leaves open what `gate.farm.toolchains` naming python sends for a hub whose own language is not python"
    fix: "In D6, state that the language seam's program becomes a list per language, which the farm's tool-skip check reads whole, and state what an extra python toolchain carries for a non-python hub: the toolchain alone with no dependencies, or the worktree's `uv.lock` dependencies under D7's rules."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D2
    summary: "D2 uses \"inert\" for the empty-scope and Whole rules but never says which paths are inert"
    fix: "In D2, define an inert path once: a path `gate.inert_paths` matches (`gateslot.Config.Inert`), or a dropped tool-output path, or name the set chosen; use that term in both bullets."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#Acceptance-criteria
    summary: "The farm acceptance criterion's \"a second call after a source change passes on the kept build\" cannot happen, since a kept build is keyed by the call's id"
    fix: "Rewrite that clause as: a second tier run of the same call starts from the kept build copied into its own run directory and passes, which shows the `.venv` runs from another directory. Evidence: `internal/gatecli/farmroute.go:414` keys the farm build by `e.callID`."
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md#Acceptance-criteria
    summary: "The last acceptance criterion lists checks for D9's own task, which this run's reviewer would hold this run to although D9 is built elsewhere"
    fix: "Replace the bullet with a `Review:` bullet that names D9 and states that this run builds none of D9's plan checks, and move the listed tests into D9's own text as what its task's criteria will hold."
---

### [BLOCKING] A pytest tier's JUnit file never returns from a farm run

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** D3 makes `results: junit` mandatory for `counter: pytest`.
The gate makes the results directory on this machine and reads the file there (`internal/gatecli/tierrun.go:807-812`), and `farmBar` already keeps a vstest tier with a results file local because "the farm would keep" it (`internal/gatecli/farmroute.go:180-181`).
No decision says how a pytest farm run's file returns, so D6 and D7 either never run or every farm run fails as having no XML file.
All four lenses raised it.

### [BLOCKING] D4 counts an import error red but fails red-first on exit 2, which an import error gives

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** pytest 9.1.1 raises `Interrupted` and exits 2 on any collection error unless `--continue-on-collection-errors` is set (the bound-breaker lens read `_pytest/main.py`).
D4's first bullet counts a named test file's import error red, and its third bullet makes exit 2 "neither red nor green".
A Python bug test that imports a function the fix adds therefore never counts red, and the tier1 acceptance row's import-error case cannot pass.
Constraints pin each exit code's meaning but not which code a collection error gives.

### [BLOCKING] The kept-file rule keeps a fixed library module's head text

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** In a library repository a source module is often imported, in-tree, by tests alone.
D4 keeps the head's text of such a changed file, so the fix itself runs on the base, the test passes and red-first refuses a genuine bug fix.
The Bound claims only a new source module is hit, and the D4 acceptance row expects a changed source module not to be kept, both against the rule as written.

### [BLOCKING] A checkout holding only .py files can count a false red

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** The base checkout lacks a new data file a changed test reads and holds the base's `pyproject.toml`.
A test failing on a missing file, or a collection broken by a changed `pythonpath`, `markers` or `testpaths`, counts red without showing the bug, so the guard passes.
dotnet keeps every changed file of a test project (`internal/gatecli/redfirstdotnet.go#keepHeadProjectFiles`), and D4 states no bound for the narrower set.

### [BLOCKING] Red-first runs gate.build in the checkout, through the linked .venv

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** `runTest` makes the checkout the request root (`internal/gatecli/run.go:129-130`), and a `shared_build` tier runs the build first (`internal/gatecli/run.go:649-650`).
D5's documented build makes `.venv` with uv, so it acts on the worktree's `.venv` through D4's link and may reach the network on every red-first call.
The support log rejects running the build in the checkout, but no decision stops the existing path from doing it.

### [MEDIUM] Packages for other platforms keep ordinary locks off the farm

**Location:** `_lym/discussion/decision-record.md#D7`

**Issue:** `uv.lock` is universal.
A Windows-only `pywin32`, an sdist-only package or a second version locked under fork markers has no sendable wheel for the farm, so D7 keeps every Python run of that hub local, although the farm's install from the export would skip most of them.

### [MEDIUM] The wheel filter treats abi3 as a Python tag

**Location:** `_lym/discussion/decision-record.md#D7`

**Issue:** A wheel named `…-cp39-abi3-manylinux_2_28_x86_64.whl` has Python tag `cp39`, which is neither generic nor the toolchain's `cp312`.
D7's filter as written drops it, so packages such as `cryptography` keep the run local.

### [MEDIUM] The listener resolves the python toolchain once, in the anchor, and falls back to the farm's own

**Location:** `_lym/discussion/decision-record.md#D6`

**Issue:** `internal/gatecli/farm.go:139-144` calls `farmlisten.CallerToolchain` in the anchor path at the listener's start, and on an error sends a toolchain with no version, so runs use the farm's own Python.
D6 resolves "in the worktree" and keeps runs local for a system Python, and neither matches that path.

### [MEDIUM] A deleted or renamed module selects no importer

**Location:** `_lym/discussion/decision-record.md#D2`

**Issue:** The head's scan holds no file at a deleted path, so an untouched test that still imports the deleted module is never linked to the change.
The narrowed gate passes, and the miss shows only at the landing gates.
The Bound does not name it.

### [MEDIUM] The uv and venv facts behind D5, D6 and D7 are unpinned

**Location:** `_lym/discussion/decision-record.md#Constraints`

**Issue:** Constraints quote uv's `--offline` and `UV_FIND_LINKS` sentences, but the record rests on more than they state.
It also rests on `uv python find` printing the `.venv` interpreter whose symlinks lead below `uv python dir`, on a copied `.venv` still running, on a managed CPython running after being moved to the farm, and on the export leaving the project out.
`uv export` emits the project unless `--no-emit-project` is given, which D7's documented build does not name.
The support log's Turn 4 itself says the offline find-links install was not settled by any source.

### [MEDIUM] A changed conftest.py that fails to import ends at exit 4

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** pytest maps `ConftestImportFailure` to `ExitCode.USAGE_ERROR` and writes no XML (pytest 9.1.1's `_pytest/config/__init__.py`).
A bug run whose new conftest fixture imports a name only the head defines therefore fails red-first instead of counting red.
No bound names it.

### [LOW] The python language's programs and its extra-toolchain role

**Location:** `_lym/discussion/decision-record.md#D6`

**Issue:** `farmwire.Language.Program` returns one name per language, and `farmPrograms` and the carried tool-skip check read that one name, yet D6 lists `python3` and `uv`.
D6 also leaves open what `gate.farm.toolchains: [python]` sends for a Go or .NET hub.

### [LOW] "Inert" is undefined in D2

**Location:** `_lym/discussion/decision-record.md#D2`

**Issue:** It could mean `gate.inert_paths`, `docs/` or the dropped tool output.
A docs-only diff is the empty scope under one reading and Whole under another.

### [LOW] The farm criterion's second call cannot reuse the kept build

**Location:** `_lym/discussion/decision-record.md#Acceptance-criteria`

**Issue:** `internal/gatecli/farmroute.go:414` keys the farm build by the call's id, so a second call builds again and never runs on the first call's kept build.

### [LOW] D9's task criteria sit in this run's acceptance criteria

**Location:** `_lym/discussion/decision-record.md#Acceptance-criteria`

**Issue:** The spec requires every decision id in a criterion (`loom-discussion-spec.md`, decision ids and acceptance coverage), but this bullet lists tests this run will not build.
A reviewer of the landed change would hold the run to them.

## Rejected

- bound-breaker F8, a kept `.venv` outliving a toolchain change: the farm build is keyed by the call's id (`internal/gatecli/farmroute.go:414`), so no kept build spans calls; the part about a copied `.venv` running elsewhere is kept in F10.
- D9's "filed by raddle" as a Decision that files a task: the parent's answer (ly:orch, creel #5873) assigns the filing to raddle and not to this run's agent, so the rubric's filing bullet does not apply.
- D3's exit-5 pass, the card-as-diff fallback and the keep-local routes as unbounded edges: D3's Bound, D1's stderr naming and D7's keep-local bullet state what each lets through.
- D7's marker-file held scheme: one marker per held name and version matches `farmwire`'s `HeldFiles` keyed by name and version and its `IsHeldMarker` ordering; no defect.
- existing-paths' note that D3 names no choke point for the exit-5 mapping: that is call-site enumeration, which the rubric leaves to Plan.
