# Python support: a python scoper and the gate, plan and farm parts that hang on it

## Goal

A Python hub gets the gated runs a Go or .NET hub gets: narrowed pytest runs, red-first judgement of a `bug` run, farm runs and a documented setup.
Plans cite Python code by quarry's Python glyphs in a separate part that waits on quarry's `v0.5.0` tag (D9).

## Scope

In:

- A scoper table that every scoper-dependent branch reads, with a `python` row beside `go`, `none` and `dotnet` (D1).
- The Python impact derivation, in a new package (D2).
- The `pytest` counter and its JUnit XML results, on this machine and on the farm (D3).
- Red-first for the python scoper (D4).
- How a run finds the interpreter and virtual environment, and which runners lym supports (D5).
- The `python` farm language: its toolchain (D6) and its dependencies (D7).
- For every farm language, a local run in place of a farm attempt whose worktree toolchain the farm neither is provisioned nor holds, and a listener drain on a changed anchor toolchain (D6).
- `docs/python-hub.md` (new) and the Python lines of `docs/gate-farm.md` (D8).
- The plan-glyph part, designed here and built as its own task once quarry tags `v0.5.0` (D9).
- `.py` among the shell guard's source files (D10).

Out:

- Test runners other than pytest (D5).
- Python dependency managers other than uv for farm runs (D7).
- A project that must be built or installed to be imported, such as one with C extensions, in the documented setup (D5).
- Any change to quarry.
- Any write to a hub's config: `gate.yaml`, `language.yaml` and `shuttle.deny_python` are set by the operator or the hub orch from the prime worktree.

## Decisions

### D1 — One scoper table, with a python row

`gate.scoper`'s values come from one table keyed by scoper name, with the rows `go`, `none`, `dotnet` and `python`.
A row holds what each scoper-dependent site reads today from a branch on the scoper name:
the scope derivation for a diff and for plan cards, the red-first mode and its changed-test reader, run and judge, whether red-first runs the shared build,
the farm language, the build-cache trims,
and whether the scoper takes Go's guards, `//lym:only` targets, carry-over and tmux prebuild.
Every site that branches on a scoper name today reads the row instead, the farm's choice of a hub's own language included, and the validation's message names the table's names.
The python row takes none of Go's extras, the same as the dotnet row.
Red-first runs the shared build under the dotnet row and not under the python row (D4).
Under the python scoper, scope `own` runs as scope `diff`, as under dotnet.
Until D9's part lands, scope `card` under the python scoper also runs as scope `diff`, naming that on stderr.

Rationale: a python branch beside each dotnet branch would add the language-literal debt `PATTERN-code-conventions` asks a touching change to move into a table.

### D2 — The python impact derivation

A new package, `internal/pythonimpact` (new), derives the test files a change reaches from Python source alone, read in Go with its own lexer.
It runs no interpreter, reads no pytest configuration and is told absolute paths, like `internal/dotnetimpact`.

- A test file is a `.py` file whose base name matches `test_*.py` or `*_test.py`, pytest's default `python_files`.
- The lexer reads every `import a.b` and `from a.b import c` statement anywhere in a file, inside functions, `try` blocks and `if TYPE_CHECKING` blocks included,
  and the string items of a `pytest_plugins` assignment.
  It skips comments and other string literals of every form, follows line continuations and parenthesized import lists,
  and resolves a relative import (`from . import x`, `from ..a import b`) against the importing file's directory.
- An imported module `a.b.c` names every file whose worktree-relative path ends in `a/b/c.py` or `a/b/c/__init__.py`, and the same for its parents `a.b` and `a`,
  since importing a submodule runs its packages' `__init__.py`.
  `from a.b import c` also names `a.b.c`, in case `c` is a submodule.
  A suffix that several files match names them all.
  The paths matched are the head's scan joined with the `.py` paths the diff deletes or renames away,
  so a file that still imports a deleted or renamed module names that module's old path.
- The closure starts from the changed `.py` files, deleted and renamed-away paths included, and adds every `.py` file that imports a file in the set, until nothing changes.
  A test file in the closure is selected, and a `conftest.py` in the closure selects every test file in its directory and below it.
- The diff's changed paths drop the tool output a Python worktree holds first:
  any path under a `.venv`, `__pycache__` or `.pytest_cache` directory or a directory holding `pyvenv.cfg`, and any `.pyc` file.
  The scan skips the same directories, and `.git`, `_lym`, `.lym` and `.scratch`.
- An inert path is a path that `gate.inert_paths` matches (`gateslot.Config.Inert`).
  A diff left with no path, or with inert paths alone, is the empty scope.
  A non-empty diff that selects no test file is NoTestFile, like dotnet's NoTestClass.
- The scope is Whole, naming the reason, when the base is empty or not an ancestor of HEAD, when a changed path is neither inert nor a `.py` file,
  such as `pyproject.toml`, `uv.lock`, `pytest.ini` or a data file, when a changed `.py` file lies outside the tier's `dir`,
  or when a git read, the scan or a source read fails.
- A narrowed tier run renders `{targets}` as the selected test files' paths relative to the tier's `dir`, in one run of the tier's command;
  a Whole run renders the tier's `all_targets`.

Bound: the closure misses a module named only in a computed string, such as `importlib.import_module` or `__import__`, a plugin entry point, a file a test reads by path, and a test file outside pytest's default names.
The landing gates run the whole suite, as for dotnet.
The suffix rule over-selects when two source roots hold a module of the same dotted name, which costs time and never misses a test.

Rationale: resolving every import by path suffix needs no source-root or namespace-package rule and stays correct for src and flat layouts.

### D3 — The pytest counter and its JUnit XML results

A tier may set `counter: pytest`, which needs `results: junit` and `{args}` in its command.
The gate puts `--junit-xml=<file>` at the front of the `{args}` words and reads the file for the run's counts and failed tests, as `results: trx` does for vstest.
A call whose own words hold a `--junit-xml` or `--junitxml` option is refused, since the gate owns it.
A collection error that the XML records counts as a failure, named by its node.
Exit code 5, pytest's "no tests were collected", is judged as exit code 0 with zero tests where the tier's result is judged,
so the gate's verdict, the green record, the halt code, the call's exit and the farm's rerun cause all read a pass.
Any other non-zero exit fails the tier and names the exit code, with no XML file or an unreadable one named too.

A farm run of a `results: junit` tier writes the file on the farm, in the run's temporary directory and outside the tree, so the stray-file check never sees it.
The hub renders every command line (`internal/gatecli/farmattempt.go:255`, `:260`) and the farm runs each line as sent (`internal/farmserve/runner.go:173-179`),
so the hub renders the gate's word as `--junit-xml="$LYM_JUNIT_FILE"`, the variable's name being one constant in `farmwire` (new),
and the run's request gains a field that asks for the file.
The gate puts that word into the line unquoted, outside the quoting the call's own `{args}` words get (`internal/gatecli/tiers.go:451`), so the farm's shell expands it.
For such a request the farm sets that variable in the run's final env (`gaterun.FinalEnv.Set`, `runner.go:163-171`) to a file in the temporary directory it makes as the run starts (`runner.go:126`).
Only the tier's `{args}` carries the word, so the build command never does.
`farmBar` keeps a `results: junit` tier with more than one invocation on this machine, as it does a vstest tier (`internal/gatecli/farmroute.go:182`), so one file never holds several invocations' runs.
A frame body is capped at `farmwire.MaxFrameBytes`, so the file cannot ride inside `farmwire.RunResult`:
the farm sends it back in results-chunk frames (new) ahead of the run's result, each of at most `farmwire.MaxChunkBytes`,
as a farm server binary travels in `UpdateChunk` frames, and sends it only when it is at most 32 MiB.
The hub writes the chunks into the run's results directory on this machine, and the counter reads the file as it reads a local one.
A farm attempt whose file is missing or larger than 32 MiB has no verdict, so the tier runs again on this machine.
A vstest tier with a results file stays on this machine, as it does today.

Bound: a tier whose `{targets}` or markers select no test passes vacuously, as a dotnet filter that matches no test does.
A `--junitxml` in the hub's `addopts` is overridden, since pytest reads the gate's option after `addopts`.
A suite whose JUnit file passes 32 MiB runs on this machine after each farm attempt.

Rationale: pytest's console output changes with plugins and verbosity, while its JUnit XML file is part of pytest itself.

### D4 — Red-first for the python scoper

The python row's red-first mode is the checkout mode dotnet uses:
the run exports the merge base's tree and runs only the tests the diff adds or changes, once, on the base's code.
A test-side directory is a directory that holds a test file and is not the tier's `dir`, together with every directory below it.
The checkout keeps the head's text of each changed test file, each changed `conftest.py`, each changed file of any extension in a test-side directory,
and each changed file pytest reads its settings from: `pyproject.toml`, `pytest.ini`, `setup.cfg` and `tox.ini`.
Every other changed file keeps the base's text.
lym links the worktree's `.venv` into the checkout, so the tier's command finds its interpreter and the locked dependencies, and the project's own modules import from the checkout (D5).
Red-first's tier runs skip the shared build, the linked `.venv` standing in for it, as D1's python row says, so red-first never runs `gate.build` in the checkout.
`internal/pythonimpact` (new) names the changed tests: each function whose name starts with `test`, at module level or in a class whose name starts with `Test`, in a test file,
whose source text, from its first decorator to the end of its body, is new or differs from the base's.
Its node id, relative to the tier's `dir`, is `<path>::<name>`, or `<path>::<Class>::<name>` with every enclosing class joined by `::`.
The tier's `{targets}` renders those node ids, and every parametrized case of a named test runs.
A named test's file that fails to import on the base ends the run at exit 4 with a `collection failure` error in the XML, whatever `--continue-on-collection-errors` says (Constraints).
Red-first gives the gate's `--junit-xml` a file of its own per invocation of each tier, in its temporary directory outside the checkout, and the gate leaves that file in place instead of removing it after counting;
red-first's python judge reads its verdict from that file, since the call's exit code reads exit 5 as 0 (D3).
The file decides at any exit code.

- A failed named test, or a `collection failure` error for a named test's file, counts as red.
- A passed named test counts as green.
- Any other error for a named test, such as a fixture's setup error, counts neither red nor green, and red-first fails naming it.
- A file with no test case and no error, as when the tier's markers deselect every named test, is unjudged, naming that on stderr.
- No file, or a file with neither a result for a named test nor an error for its file, is neither red nor green: red-first fails naming the exit code, so a broken environment never counts red.

Bound: the base runs with the head's dependencies, since the checkout uses the worktree's `.venv`.
A named test's file that fails to import stops collection for the whole run, so the named tests of the run's other files have no result in it and count neither red nor green.
A changed pytest settings file keeps the head's text, so its other tables also come from the head.
A change only to a fixture or helper names no test, so red-first finds no test.
A changed `conftest.py` that imports a name only the head's source defines ends at exit 4 with no XML, so red-first fails naming exit 4 instead of counting red.
A source module in a test-side directory, as in a layout that keeps tests beside their modules, keeps the head's text,
so the fix runs on the base, a test of it passes and red-first refuses the run; the parent's `No test seam` entry lifts it.
A new helper module in the tier's `dir` itself keeps the base's text, which lacks it, so a test importing it counts red without showing the bug.

Rationale: Python has no overlay, and the head's test code over the base's code is the comparison red-first asks for.
A conftest.py does not make its directory test-side, since a conftest.py at the root would make every source module test-side.

### D5 — Interpreter, virtual environment and runner

lym finds and runs no interpreter for a gate run on this machine: the python scoper reads source in Go, and the hub's `gate.build` and tier commands name the interpreter.
The documented setup keeps one `.venv` per worktree, made by `gate.build` with uv, which every tier reaches through `shared_build: true`,
and which red-first reaches through its link instead (D4).
The `.venv` holds the lock's third-party packages and never the project itself:
the project's modules import from the tree through pytest's `pythonpath` setting, such as `pythonpath = ["src"]` in `pyproject.toml`.
Tiers run `.venv/bin/python -m pytest`, never a venv script, and `gate.build` makes `.venv` with `uv venv --relocatable`, which uv documents as movable (Constraints),
so a kept farm build's `.venv` runs from another directory.
pytest is the one runner lym documents and counts; a unittest or doctest suite runs through pytest's own collection.

Rationale: a venv without the project points at no worktree, so red-first's checkout (D4) and a farm's kept build import the tree they run in;
and it needs no build backend, which the farm could not install offline.

### D6 — The python farm language and its toolchain

`farmwire` gains the language `python` (new).
The language seam's program becomes a list per language, which `farmPrograms` and the carried tool-skip check read whole:
python's list is `python3` and `uv`, and Go's and .NET's each hold their one program.
A hub whose scoper is `python` runs that language, and `gate.farm.toolchains` may name it for another hub.
Each farm attempt resolves the toolchain in the worktree, through `farmlisten.CallerToolchain`, as it does for Go and .NET:
the python row takes the interpreter `uv python find` prints there and resolves it, through its symlinks, to the uv-managed install it belongs to below the directory `uv python dir` prints.
The toolchain's distribution is that install's directory, and the caller's `uv` binary travels into the distribution's `bin` directory;
the hub-side language seam gains the extra files a toolchain carries from outside its root for this.
The toolchain's version is the interpreter's version with the uv version appended, so a change of either provisions again.
Its form is `<CPython version>+uv<uv version>`, such as `3.12.7+uv0.13.9` from `--version`'s `Python 3.12.7` and uv 0.13.9,
since the farm names the toolchain's directory by the version (`internal/farmserve/runner.go:233`), and the python row's version check accepts that form.
A run's settings make uv offline and local:
`UV_OFFLINE=1`, `UV_FIND_LINKS` set to the farm's wheel directory (D7), `UV_PYTHON` set to the toolchain's interpreter and `UV_CACHE_DIR` inside the run's temporary directory.

The python row's resolution fails when the worktree's interpreter lies outside `uv python dir`, such as a system Python,
and the attempt's existing fallback then keeps the tier run on this machine, naming that the worktree's toolchain is unknown.

The farm holds only the toolchain the listener provisions, which the listener resolves once, as it starts, in the hub's anchor worktree
(`farmlisten.CallerToolchain` in `location.AnchorPath()`, `internal/gatecli/farm.go:139-144`, and the same for extras at `:154`, `:196`), and it sends only that distribution (`internal/farmlisten/provision.go:114-125`).
The farm refuses a run naming a version it does not hold (`internal/farmserve/runner.go:233-236`), which leaves the attempt with no verdict (`internal/gatecli/farmattempt.go:551-552`) and runs the tier again on this machine.
So a python hub's anchor worktree holds `gate.build`'s `.venv` (D8), and the listener's state record gains the toolchains it provisions and those the farm's hello reports holding, rewritten on each hello.
For every language, an attempt whose worktree toolchain is none of those falls back to this machine before it sends the run, naming the worktree's version and the provisioned one,
with the way forward: remake the worktree's toolchain as the anchor's, or, to move the hub to the worktree's, rebuild the anchor's.
With no provisioned version, as when the anchor holds no `.venv`, the line names that missing `.venv` (D8) instead.
The listener drains when the anchor's toolchain resolves to another version than the one it provisions, beside its drain on a replaced binary, config or token (`internal/gatecli/farm.go:130-138`),
so the next gate call starts a listener that provisions the rebuilt one.
A worktree whose `.venv` was made from another CPython patch or uv version than the anchor's, and which the farm does not hold, so runs on this machine.
A `gate.farm.toolchains` entry naming python on a hub of another language sends the toolchain alone, with no dependencies.

Bound: on a hub of another language, a test that needs a third-party Python package fails on the farm.
A uv-managed CPython that does not run from the farm's toolchain directory, or a `.venv` that does not run from a kept build's copy, makes the farm's `gate.build` or tier command exit non-zero (Open risks).
The gate reads that as a failed tier and runs no rerun on this machine:
`gate.build` is the run's first command, which ends the run at a non-zero exit (`internal/gaterun/attempt.go:80`, `internal/gatecli/farmattempt.go:238-239`),
and of a run with a verdict only a shortage marker in its output, a crash signal or a memory-guard stop leads to a rerun (`internal/gatecli/farmroute.go:422-438`, `internal/gatecli/tierrun.go:651-661`).
The tier fails at `gate.build` or at its first command with the interpreter's error and no test run.
So every python tier the farm runs fails until the tiers run on this machine:
`beam.gate_host: local` or each python tier's `farm: false`, set from the prime, keeps every call's runs here, and `--host local` keeps one call's.

Rationale: a uv-managed CPython install is self-contained and so can be sent; a farm run needs a known Python version for D7's wheel choice.

### D7 — The python farm dependencies

A Python worktree's dependencies are the packages its root `uv.lock` names, read by lym with a TOML library added to `go.mod`.
lym reads only a lock whose `version` is 1.
Each package version whose source is a registry, and which the farm's install needs, is one dependency, by its name and version.
The farm's install needs a package version when it is reachable from the project's own package over dependency edges whose `marker` is true on the farm,
optional and dev dependency edges included, as the export's lines carry a parent's marker down to its dependencies.
lym evaluates a marker for Linux, the hub machine's architecture and the toolchain's CPython version,
reading its `sys_platform`, `platform_system`, `os_name`, `platform_machine`, `implementation_name`, `platform_python_implementation`,
`python_version` and `python_full_version` terms, and counts a term of any other name as true.
So a Windows-only package and a second version locked under fork markers for another Python version are no dependency, as the farm's install from the export skips them.
The project's own package, and a package with an editable, path, directory or virtual source, is no dependency.
The farm's python dependency root holds a wheel directory, flat for `UV_FIND_LINKS`, and one marker file per held name and version beside it, outside the wheel directory.
A dependency's marker is its held file, written after its wheels, as a NuGet package's metadata file is.
The hub's listener sends a missing dependency's wheels by fetching the URLs `uv.lock` lists, checking each against the lock's `sha256` hash.
Of a package's wheels it sends those whose name's three tags all fit:

- a Python tag that is generic (`py3`, `py2.py3`) or the toolchain's own `cpXY`, or a `cpNM` at or below the toolchain's version when the ABI tag is `abi3`;
- an ABI tag of `none`, `abi3` or the toolchain's own `cpXY`;
- a platform tag of `any` or a Linux tag of the hub machine's architecture.

The documented `gate.build` makes `.venv` with `uv venv --relocatable` and installs the output of `uv export --frozen --no-emit-project --format requirements-txt` with `uv pip install -r`,
never with `uv sync`, so it installs offline from the wheel directory on a farm.

The farm route keeps a call's Python tier runs on this machine before placing them, naming the reason on stderr,
when the worktree's lock names a git source or a dependency with no sendable wheel, when its `version` is not 1, or when no `uv.lock` is readable.

Bound: a wheel fetch reaches the lock's URLs from the hub machine and never from the farm; a hash mismatch fails the send and keeps the run local.
A dependency with no sendable wheel, such as an sdist-only package, keeps the run local, since the farm cannot build it offline.
A wheel whose `manylinux` level needs a newer glibc than the farm's fails the farm build, so the farm's glibc must be at least as new as the wheels'.

Rationale: the lock's wheel URLs and hashes name exactly the files an offline install needs.

### D8 — The Python hub setup doc

`docs/python-hub.md` (new) sits beside `docs/dotnet-hub.md` and describes a Python hub's setup:

- `gate.scoper: python` and what D2 narrows and when it runs whole, with its bound.
- `gate.build` making `.venv` from the lock's export without the project, pytest's `pythonpath`, and tiers running `.venv/bin/python -m pytest {targets} {args}` with `counter: pytest`, `results: junit` and `shared_build: true`, a tier choosing its tests by pytest markers in its command (D5).
- `.venv`, `__pycache__` and `.pytest_cache` in `.gitignore`.
- Red-first's linked `.venv` and its bounds (D4).
- The gate keys for a Python hub, keeping the whole suite to the landing gates.
- `gate.refuse_raw` listing `pytest` and `python -m pytest`.
- `language.skills` with `scribe:python-comments`, `scribe:python-testing` and `scribe:python-build`, and `language.rename_tools` naming rope.
- `shuttle.deny_python: false`, since a Python hub's agents run Python.
- The farm: a uv-managed CPython, the anchor worktree's `.venv` that the farm listener resolves its toolchain in, a worktree of another toolchain running on this machine, `uv.lock`, the glibc bound, the JUnit file's 32 MiB bound, and what keeps a run local (D3, D6, D7).
  Among them, how a CPython that does not run from the farm's directory shows and the settings that keep the tiers on this machine (D6's bound).

`docs/gate-farm.md` names the python language and its toolchain and dependencies beside Go's and .NET's.

Rationale: the operator asked for a documented setup; the hub's config stays the operator's to apply.

### D9 — The plan-glyph part, waiting on quarry v0.5.0

This part is designed here and built as its own task, filed by raddle, which waits on quarry tagging `v0.5.0` with the Python alphabet and on lym's `go.mod` taking it.
Nothing in D1 to D8 or D10 depends on it.
It takes quarry's Python glyphs as the quarry repository's glyph document, docs/glyph.md there, states them at `v0.5.0`.

- A plan's language may be `python`, and `.py` files count as Python evidence in the plan's language-mismatch check.
- The plan gate's `method` check for a missing `func (` applies to Go alone; a Python `method` is checked by quarry's kind.
- The citation check of a loom record tests `.py` paths and Python glyphs as it does `.go` and `.cs`.
- A Python plan's card seeds are the cards' target files and the files whose unit a glyph target names;
  scope `card` under the python scoper then derives from those seeds with D2's closure, in place of D1's fallback to `diff`.
- Every `.go`- or `.cs`-keyed plan check this part touches reads a language table row, per D1's rule.

Its task's acceptance criteria will hold a tier0 plan-validation test that accepts a `python` plan whose cards cite `.py` files and Python glyphs
and flags a `.py` card under a `go` plan as a language mismatch;
tests that the record citation check resolves a Python glyph and that card scope under the python scoper derives from the card seeds;
and a test that no Go `func (` check fires on a Python method.

Bound: a re-sign compares heads only, since quarry predicts kind `method` for a def under a def where extraction says `function`.

Rationale: the parent's answer (ly:orch, creel #5873) keeps this part separate, waiting on quarry, and quarry owns the grammar.

### D10 — `.py` among the shell guard's source files

The shell guard's source-file list gains `py`, so an agent's `sed -i`, heredoc or redirect into a `.py` file is refused as one into a `.go` or `.cs` file is.

Rationale: a Python hub's agents edit Python sources, and `PATTERN-shell-guard-table` keeps the guard in its one table.

## Constraints

- `PATTERN-code-conventions`: no new branch on a language literal; D1's table holds every scoper-dependent choice, and D9's plan checks read a language row.
- `PATTERN-gate-farm`: only the tree, builds, toolchain and dependencies travel, and a run stays off the network (D6, D7).
- `PATTERN-lym-files`: the checkout's `.venv` link goes through `fslink` (D4).
- `PATTERN-test-stand-ins`: pytest, uv and CPython are outside the repository.
  The pytest counter's tier0 test reads JUnit XML files recorded from a real pytest by a contract test, each recording naming its command, date and pytest version;
  the `uv.lock` reader's tier0 test reads a lock recorded from a real `uv lock` the same way.
- `PATTERN-test-speed`: few broad tests, by tier; a test that needs a real `python3`, uv or pytest runs in tier1 and skips when the program is not on PATH, as the .NET tests do for `dotnet`.
- `shuttle.deny_python` guards agent shell commands only, through `lym shuttle hook-python-allowed`, and matches in command position, so lym's own hub keeps its deny while its gate runs pytest in tests.
- pytest facts (pytest docs, exit codes and output pages, read 2026-12-05): exit code 5 means "No tests were collected", and exit codes 2, 3 and 4 are an interrupt, an internal error and a usage error;
  the JUnit option is spelled `--junit-xml=path`, added in pytest 4.0; the `pythonpath` ini setting exists from pytest 7.0.
- pytest facts (pytest 9.1.1's `_pytest/main.py` and `_pytest/junitxml.py`, read on disk 2026-12-05):
  a file-path argument whose module fails to import raises `Interrupted("N errors during collection")` and exits 2 unless `--continue-on-collection-errors` is given (`main.py:398-401`);
  a node-id argument `path::name` whose module fails to import has its collect failure reported (`main.py:974-980`), is listed as not found (`:1017-1019`)
  and raises `UsageError` with or without that flag (`:852-862`);
  that exits 4 (`:331-333`) and still runs `pytest_sessionfinish` (`:363-367`), so the JUnit file holds an `error` with message `collection failure` (`junitxml.py:210`);
  a `conftest.py` that fails to import raises `ConftestImportFailure`, which `_pytest/config/__init__.py` maps to exit 4 (`ExitCode.USAGE_ERROR`) before any XML is written.
- uv facts (uv docs, read 2026-12-05): `uv python find` "will display the path to the first available Python executable";
  `--offline` makes uv "only use locally cached data and locally available files", and `UV_FIND_LINKS` gives "additional locations to search for packages";
  a find-links path "must be a directory that contains packages as wheel files (`.whl`) or source distributions" "at the top level", and the option "May also be set with the `UV_FIND_LINKS` environment variable" (CLI, `uv pip install`),
  so an offline `uv pip install` reads the flat wheel directory;
  `uv python dir` shows "the uv Python installation directory", and Python versions "are installed into the uv Python directory, which can be retrieved with `uv python dir`" (CLI);
  existing virtual environments "will keep referring to the old location" of their Python (storage), so a `.venv` made from a managed CPython refers to its install below that directory;
  `uv venv --relocatable` makes an environment that "can be moved around and redistributed without invalidating its associated entrypoint", guaranteed only "for standard `console_scripts` and `gui_scripts`" (CLI, `uv venv`);
  "The uv Python distributions are self-contained, highly-portable, and performant." (concepts, Python versions);
  uv's cache layout is internal and "it's never safe to modify the cache directly", so lym never writes or sends a uv cache.
- uv facts (uv 0.13.9, run 2026-12-05 in a throwaway project made by `uv init` and `uv venv`):
  `uv python find` in the project printed `<project>/.venv/bin/python`, and `readlink -f` of it printed the interpreter the venv was made from;
  `uv export --frozen --format requirements-txt` printed `-e .` for the project, and with `--no-emit-project` it printed no requirement line.
- `uv.lock` keys (a recorded lock of `version = 1`, `revision = 5`): the lock's top-level `resolution-markers` list,
  a `marker` on a dependency entry, such as `{ name = "colorama", marker = "sys_platform == 'win32'" }`,
  and a name locked at two versions, whose dependency entries carry `version` and a `marker` each.
- The hub machine and its farm share an architecture, which a toolchain sent from the hub already assumes.

## Auto-mode assumptions

- pytest only (D5).
- uv and `uv.lock` version 1 only, for farm runs (D7).
- Imports resolved by path suffix (D2).
- A `conftest.py` selects the tests below it (D2).
- The project stays out of `.venv` (D5).
- A uv-managed CPython or no farm (D6).
- A uv-managed CPython runs from the farm's toolchain directory, a risk accepted with its cost (D6, Open risks).
- Card scope as diff until D9 (D1).

## Open risks

- `uv.lock`'s format is uv's own; a uv release that bumps its `version` keeps Python runs local until lym reads the new version.
- No uv document states that a uv-managed CPython runs from a directory other than the one it was installed in, as the farm's toolchain directory is;
  "self-contained, highly-portable" is the nearest sentence (Constraints).
  Observing it needs a Python run, which `shuttle.deny_python` refuses in the session writing this record.
  The design accepts the risk, with its cost in D6's bound, and the tier1 farm test observes the fact on a farm;
  the operator can observe it sooner by setting `shuttle.deny_python: false` for one run that copies a managed CPython and a `.venv` made from it elsewhere and runs the copy.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 3: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-3-review.md; fixer report: _lym/reviews/discussion/round-3-fixer-report.md.
  - uv-venv-facts-unpinned (class design, severity MEDIUM, open in rounds 1, 2, 3)
<!-- /lym:carry-over Discussion-Review -->

## Acceptance criteria

- One table-driven tier0 test pins D1: each scoper row's red-first mode, whether red-first runs the shared build, farm language, extras and `own`/`card` mapping;
  `gate.scoper: python` validates; an unknown name is refused naming the table's names; the existing go and dotnet gatecli tests pass unchanged.
- One table-driven tier0 test over fixture trees pins D2: a changed module selects the test files that import it directly and through another module;
  a relative import, an import inside a function, one in an `if TYPE_CHECKING` block and a `pytest_plugins` item are read, and an import in a string or comment is not;
  `from a import b` reaches `a/b.py`; a src layout and a flat layout both resolve;
  a changed `conftest.py` and a module a `conftest.py` imports select the test files below it;
  a deleted module selects the untouched test files that still import it;
  `pyproject.toml`, `uv.lock` and a `.py` file outside `dir` run Whole with their reasons; a diff of `gate.inert_paths` paths alone is empty; a change no test reaches is NoTestFile;
  untracked `.venv`, `__pycache__` and `.pytest_cache` content leaves the scope as it was.
- A tier0 test pins D3's counter over recorded JUnit XML files: counts, a failed test, a collection error counted as a failure, exit code 5 judged a zero-test pass by the gate's verdict and the green record, a missing XML file failing the tier, and a refused own `--junit-xml` word;
  a JUnit file sent back in results-chunk frames ahead of the run's result is counted as a local one, the farm command line carries the JUnit variable while the build command does not,
  a `results: junit` tier with two invocations stays on this machine, and a farm attempt whose file is missing or over 32 MiB has no verdict.
- A tier1 contract test runs a real pytest over a small fixture suite and compares the counts and failures the counter reads with the recorded files' (D3); it skips when `python3` or pytest is not on PATH.
- A tier0 test pins D4's changed-test names and kept files: a new test function, a changed method in a nested `Test*` class with its full node id, a decorator-only change, an unchanged test not named, a method in a class not named `Test*` not named;
  a changed helper and a changed data file in a test-side directory and a changed `pyproject.toml` kept with the head's text,
  while a changed source module under `src/`, outside every test-side directory, that only a test file imports keeps the base's text.
- A tier1 test runs `lym gate red-first` under the python scoper on a fixture hub with a `.venv` holding pytest and a `pythonpath` setting: a test that fails on the base's source passes red-first, proving the base's code ran; one that passes on the base fails it;
  a test whose file fails to import on the base counts red at exit 4, with the collection error in the XML; a tier whose markers deselect the test is unjudged;
  and the worktree's `.venv` is unchanged after red-first (D4, D5).
- A tier0 test pins D7's lock reading and wheel choice over a recorded `uv.lock`: registry packages become dependencies, the project and editable sources do not, a git source keeps the run local,
  a Windows-only package, a package reached only through it and a second version under a fork marker for another Python version are no dependency,
  and the tag filter keeps only the fitting wheels, a `cp39-abi3` Linux wheel among them on a `cp312` toolchain.
- A tier0 test pins D6's toolchain choice: a `.venv` interpreter linked into an install under `uv python dir` resolves to that install, with uv carried in its `bin`; one outside it fails the resolution, and the attempt runs locally naming the reason;
  python's program list holds `python3` and `uv`; the version reads `3.12.7+uv0.13.9` for CPython 3.12.7 and uv 0.13.9;
  a worktree toolchain that is neither the listener's provisioned one nor one the farm holds keeps the run on this machine, naming both versions and the way forward;
  a changed anchor toolchain drains the listener.
- A tier1 farm test, beside the .NET farm test, runs a Python hub's `shared_build` tier on a test farm with a uv-managed CPython and a lock of one small pure-Python wheel, using the build command `docs/python-hub.md` (new) documents:
  the toolchain and the wheel are sent, the build installs offline, the tier passes with its counts read from the JUnit file the farm returned,
  and a second tier run of the same call starts from the kept build copied into its own run directory and passes, which shows the `.venv` runs from another directory (D3, D5, D6, D7);
  it skips when `uv` is not on PATH or `uv python list --only-installed` lists no uv-managed CPython.
- A tier0 shell guard test refuses a redirect into a `.py` file (D10).
- `Review:` `docs/python-hub.md` (new) states each point D8 lists, D5's setup among them, and `docs/gate-farm.md` names the python language, its toolchain, its wheel dependencies and what keeps a run local (D5, D8).
- `Review:` this run builds none of D9's plan checks; D9's text names the criteria its own task will hold (D9).
