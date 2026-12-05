# Python support: a python scoper and the gate, plan and farm parts that hang on it

## Goal

A Python hub gets the gated runs a Go or .NET hub gets: narrowed pytest runs, red-first judgement of a `bug` run, farm runs and a documented setup.
Plans cite Python code by quarry's Python glyphs in a separate part that waits on quarry's `v0.5.0` tag (D9).

## Scope

In:

- A scoper table that every scoper-dependent branch reads, with a `python` row beside `go`, `none` and `dotnet` (D1).
- The Python impact derivation, in a new package (D2).
- The `pytest` counter and its JUnit XML results (D3).
- Red-first for the python scoper (D4).
- How a run finds the interpreter and virtual environment, and which runners lym supports (D5).
- The `python` farm language: its toolchain (D6) and its dependencies (D7).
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
the scope derivation for a diff and for plan cards, the red-first mode and its changed-test reader, run and judge, the farm language, the build-cache trims,
and whether the scoper takes Go's guards, `//lym:only` targets, carry-over and tmux prebuild.
Every site that branches on a scoper name today reads the row instead, the farm's choice of a hub's own language included, and the validation's message names the table's names.
The python row takes none of Go's extras, the same as the dotnet row.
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
- The closure starts from the changed `.py` files and adds every `.py` file that imports a file in the set, until nothing changes.
  A test file in the closure is selected, and a `conftest.py` in the closure selects every test file in its directory and below it.
- The diff's changed paths drop the tool output a Python worktree holds first:
  any path under a `.venv`, `__pycache__` or `.pytest_cache` directory or a directory holding `pyvenv.cfg`, and any `.pyc` file.
  The scan skips the same directories, and `.git`, `_lym`, `.lym` and `.scratch`.
- A diff left with no path, or only inert paths, is the empty scope.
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

Bound: a tier whose `{targets}` or markers select no test passes vacuously, as a dotnet filter that matches no test does.
A `--junitxml` in the hub's `addopts` is overridden, since pytest reads the gate's option after `addopts`.

Rationale: pytest's console output changes with plugins and verbosity, while its JUnit XML file is part of pytest itself.

### D4 — Red-first for the python scoper

The python row's red-first mode is the checkout mode dotnet uses:
the run exports the merge base's tree and runs only the tests the diff adds or changes, once, on the base's code.
The checkout keeps the head's text of each changed test file, each changed `conftest.py`, and each changed `.py` file that only test files and `conftest.py` files import, by D2's import reading.
lym links the worktree's `.venv` into the checkout, so the tier's command finds its interpreter and the locked dependencies, and the project's own modules import from the checkout (D5).
`internal/pythonimpact` (new) names the changed tests: each function whose name starts with `test`, at module level or in a class whose name starts with `Test`, in a test file,
whose source text, from its first decorator to the end of its body, is new or differs from the base's.
Its node id, relative to the tier's `dir`, is `<path>::<name>`, or `<path>::<Class>::<name>` with every enclosing class joined by `::`.
The tier's `{targets}` renders those node ids, and every parametrized case of a named test runs.

- A failed test, or a collection or import error of a named test's file, in the XML counts as red.
- A run that collects no named test, exit 5, as when the tier's markers deselect it, is unjudged, naming that on stderr.
- A run with no XML file, or exit 2, 3 or 4, is neither red nor green: red-first fails naming the exit code, so a broken environment never counts red.

Bound: the base runs with the head's dependencies, since the checkout uses the worktree's `.venv`.
A change only to a fixture or helper names no test, so red-first finds no test.
A new source module that only tests import keeps the head's text, so a test of it passes on the base and red-first refuses the run; the parent's `No test seam` entry lifts it.

Rationale: Python has no overlay, and the head's test code over the base's code is the comparison red-first asks for.

### D5 — Interpreter, virtual environment and runner

lym finds and runs no interpreter for a gate run on this machine: the python scoper reads source in Go, and the hub's `gate.build` and tier commands name the interpreter.
The documented setup keeps one `.venv` per worktree, made by `gate.build` with uv, which every tier reaches through `shared_build: true`.
The `.venv` holds the lock's third-party packages and never the project itself:
the project's modules import from the tree through pytest's `pythonpath` setting, such as `pythonpath = ["src"]` in `pyproject.toml`.
Tiers run `.venv/bin/python -m pytest`, never a venv script, so a kept farm build's `.venv` runs from any directory.
pytest is the one runner lym documents and counts; a unittest or doctest suite runs through pytest's own collection.

Rationale: a venv without the project points at no worktree, so red-first's checkout (D4) and a farm's kept build import the tree they run in;
and it needs no build backend, which the farm could not install offline.

### D6 — The python farm language and its toolchain

`farmwire` gains the language `python` (new), whose programs on a run's PATH are `python3` and `uv`.
A hub whose scoper is `python` runs that language, and `gate.farm.toolchains` may name it for another hub.
The hub side resolves the interpreter `uv python find` prints in the worktree, through its symlinks, to the uv-managed install it belongs to below the directory `uv python dir` prints.
The toolchain's distribution is that install's directory, and the caller's `uv` binary travels into the distribution's `bin` directory;
the hub-side language seam gains the extra files a toolchain carries from outside its root for this.
The toolchain's version is the interpreter's version as its `--version` prints it, with the uv version appended, so a change of either provisions again.
A run's settings make uv offline and local:
`UV_OFFLINE=1`, `UV_FIND_LINKS` set to the farm's wheel directory (D7), `UV_PYTHON` set to the toolchain's interpreter and `UV_CACHE_DIR` inside the run's temporary directory.

An interpreter outside `uv python dir`, such as a system Python, sends no toolchain, and the hub's Python tier runs stay on this machine, naming the reason on stderr.

Rationale: a uv-managed CPython install is self-contained and so can be sent; a farm run needs a known Python version for D7's wheel choice.

### D7 — The python farm dependencies

A Python worktree's dependencies are the packages its root `uv.lock` names, read by lym with a TOML library added to `go.mod`.
lym reads only a lock whose `version` is 1.
Each package whose source is a registry is one dependency, by its name and version.
The project's own package, and a package with an editable, path, directory or virtual source, is no dependency.
The farm's python dependency root holds a wheel directory, flat for `UV_FIND_LINKS`, and one marker file per held name and version beside it, outside the wheel directory.
A dependency's marker is its held file, written after its wheels, as a NuGet package's metadata file is.
The hub's listener sends a missing dependency's wheels by fetching the URLs `uv.lock` lists, checking each against the lock's `sha256` hash.
Of a package's wheels it sends those whose platform tag is `any` or a Linux tag of the hub machine's architecture,
and whose Python tag is generic (`py3`, `py2.py3`), `abi3` or the toolchain's own `cpXY`.
The documented `gate.build` installs from the lock's export with `uv pip`, never with `uv sync`, so it installs offline from the wheel directory on a farm.

The farm route keeps a call's Python tier runs on this machine before placing them, naming the reason on stderr,
when the worktree's lock names a git source or a package with no sendable wheel, when its `version` is not 1, or when no `uv.lock` is readable.

Bound: a wheel fetch reaches the lock's URLs from the hub machine and never from the farm; a hash mismatch fails the send and keeps the run local.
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
- The farm: a uv-managed CPython, `uv.lock`, the glibc bound, and what keeps a run local (D6, D7).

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
- uv facts (uv docs, read 2026-12-05): `uv python find` "will display the path to the first available Python executable";
  `--offline` makes uv "only use locally cached data and locally available files", and `UV_FIND_LINKS` gives "additional locations to search for packages", so an offline `uv pip install` reads the wheel directory;
  uv's cache layout is internal and "it's never safe to modify the cache directly", so lym never writes or sends a uv cache.
- The hub machine and its farm share an architecture, which a toolchain sent from the hub already assumes.

## Auto-mode assumptions

- pytest only (D5).
- uv and `uv.lock` version 1 only, for farm runs (D7).
- Imports resolved by path suffix (D2).
- A `conftest.py` selects the tests below it (D2).
- The project stays out of `.venv` (D5).
- A uv-managed CPython or no farm (D6).
- Card scope as diff until D9 (D1).

## Open risks

- `uv.lock`'s format is uv's own; a uv release that bumps its `version` keeps Python runs local until lym reads the new version.

## Acceptance criteria

- One table-driven tier0 test pins D1: each scoper row's red-first mode, farm language, extras and `own`/`card` mapping; `gate.scoper: python` validates; an unknown name is refused naming the table's names; the existing go and dotnet gatecli tests pass unchanged.
- One table-driven tier0 test over fixture trees pins D2: a changed module selects the test files that import it directly and through another module;
  a relative import, an import inside a function, one in an `if TYPE_CHECKING` block and a `pytest_plugins` item are read, and an import in a string or comment is not;
  `from a import b` reaches `a/b.py`; a src layout and a flat layout both resolve;
  a changed `conftest.py` and a module a `conftest.py` imports select the test files below it;
  `pyproject.toml`, `uv.lock` and a `.py` file outside `dir` run Whole with their reasons; an inert-only diff is empty; a change no test reaches is NoTestFile;
  untracked `.venv`, `__pycache__` and `.pytest_cache` content leaves the scope as it was.
- A tier0 test pins D3's counter over recorded JUnit XML files: counts, a failed test, a collection error counted as a failure, exit code 5 judged a zero-test pass by the gate's verdict and the green record, a missing XML file failing the tier, and a refused own `--junit-xml` word.
- A tier1 contract test runs a real pytest over a small fixture suite and compares the counts and failures the counter reads with the recorded files' (D3); it skips when `python3` or pytest is not on PATH.
- A tier0 test pins D4's changed-test names and kept files: a new test function, a changed method in a nested `Test*` class with its full node id, a decorator-only change, an unchanged test not named, a method in a class not named `Test*` not named, and a helper only tests import kept with the head's text while a changed source module is not.
- A tier1 test runs `lym gate red-first` under the python scoper on a fixture hub with a `.venv` holding pytest and a `pythonpath` setting: a test that fails on the base's source passes red-first, proving the base's code ran; one that passes on the base fails it; a test whose file fails to import on the base counts red; a tier whose markers deselect the test is unjudged (D4, D5).
- A tier0 test pins D7's lock reading and wheel choice over a recorded `uv.lock`: registry packages become dependencies, the project and editable sources do not, a git source keeps the run local, and the platform and Python tag filter keeps only the fitting wheels.
- A tier0 test pins D6's toolchain choice: a `.venv` interpreter linked into an install under `uv python dir` resolves to that install, with uv carried in its `bin`; one outside it sends none and keeps the run local.
- A tier1 farm test, beside the .NET farm test, runs a Python hub's `shared_build` tier on a test farm with a uv-managed CPython and a lock of one small pure-Python wheel, using the build command `docs/python-hub.md` (new) documents:
  the toolchain and the wheel are sent, the build installs offline, the tier passes, and a second call after a source change passes on the kept build while testing the changed source (D5, D6, D7); it skips when `uv` is not on PATH.
- A tier0 shell guard test refuses a redirect into a `.py` file (D10).
- `Review:` `docs/python-hub.md` (new) states each point D8 lists, D5's setup among them, and `docs/gate-farm.md` names the python language, its toolchain, its wheel dependencies and what keeps a run local (D5, D8).
- For D9's own task: a tier0 plan-validation test accepts a `python` plan whose cards cite `.py` files and Python glyphs and flags a `.py` card under a `go` plan as a language mismatch;
  the record citation check resolves a Python glyph; card scope under the python scoper derives from the card seeds; and no Go `func (` check fires on a Python method (D9).
