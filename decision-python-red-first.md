## Goal

Red-first for the python scoper: the base's code under the head's tests, judged from the JUnit file

Takes: D4 whole: a red-first kind `python-checkout` (new) declared in internal/langtable, registered in gatecli's redFirstKinds and named in the python row of internal/langtable/languages.yaml, with docs/languages.md's kinds table, test-side directories and the kept files, the worktree's .venv linked into the checkout through fslink, no shared build in red-first, pythonimpact's changed-test names and node ids, a JUnit file per invocation kept after counting, and the python judge's verdicts read from that file at any exit code. D5's steps for a gate run: lym finds and runs no interpreter, and red-first reaches the .venv through its link; the documented setup is python-hub-docs' part of D5.
Delivers: lym gate red-first judges a bug run on a python hub red or green from the base's code under the head's changed tests.
Exports: pythonimpact.ChangedTests, langtable.RedFirstPythonCheckout and its redFirstKinds entry in gatecli (redfirstpython.go beside redfirstdotnet.go)

## Scope

The part changes these packages:

- internal/pythonimpact (about 450 changed lines)
- internal/gatecli (about 650 changed lines)
- internal/langtable (about 15 changed lines, languages.yaml's python row among them)
- docs (about 5 changed lines, docs/languages.md's red-first kinds)

## Decisions

### D4 — Red-first for the python scoper

Red-first for python is a red-first kind of its own, `python-checkout` (new), which the language table declares beside `go-overlay` and `dotnet-checkout`,
gatecli's `redFirstKinds` registers, and the python row of `internal/langtable/languages.yaml` names in place of `none`.
It works as `dotnet-checkout` does:
the run exports the merge base's tree and runs only the tests the diff adds or changes, once, on the base's code.
A test-side directory is a directory that holds a test file and is not the tier's `dir`, together with every directory below it.
The checkout keeps the head's text of each changed test file, each changed `conftest.py`, each changed file of any extension in a test-side directory,
and each changed file pytest reads its settings from: `pyproject.toml`, `pytest.ini`, `setup.cfg` and `tox.ini`.
Every other changed file keeps the base's text.
lym links the worktree's `.venv` into the checkout, so the tier's command finds its interpreter and the locked dependencies, and the project's own modules import from the checkout (D5).
Red-first's tier runs skip the shared build, the linked `.venv` standing in for it, as the python row's `red_first_shared_build: false` says, so red-first never runs `gate.build` in the checkout.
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

## Constraints

- `PATTERN-code-conventions` and `PATTERN-language-table`: no new branch on a language literal; the language table (`internal/langtable`, `docs/languages.md`) holds every language-dependent choice, and code sits only behind a kind a row names, one registry per concern.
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

## Acceptance criteria

- The existing red-first registry test covers `python-checkout`, and the shipped table's python row names it.
- A tier0 test pins D4's changed-test names and kept files: a new test function, a changed method in a nested `Test*` class with its full node id, a decorator-only change, an unchanged test not named, a method in a class not named `Test*` not named;
  a changed helper and a changed data file in a test-side directory and a changed `pyproject.toml` kept with the head's text,
  while a changed source module under `src/`, outside every test-side directory, that only a test file imports keeps the base's text.
- A tier1 test runs `lym gate red-first` under the python scoper on a fixture hub with a `.venv` holding pytest and a `pythonpath` setting: a test that fails on the base's source passes red-first, proving the base's code ran; one that passes on the base fails it;
  a test whose file fails to import on the base counts red at exit 4, with the collection error in the XML; a tier whose markers deselect the test is unjudged;
  and the worktree's `.venv` is unchanged after red-first (D4, D5).
