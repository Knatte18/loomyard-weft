## Goal

One scoper table with a python row, the python impact derivation and .py in the shell guard

Takes: D1 whole: one table keyed by scoper name with rows go, none, dotnet and python, read by every site that branches on a scoper name today (gateslot's red-first mode map, scoperSources and validation; gatecli's scope.go, tiers.go, run.go, only.go, green.go and farmroute.go's scoperLanguages; buildcache's trim map; beamcli's dobbyprime skip), the validation message naming the table's names, own as diff and card as diff with a stderr line under python. Of the python row, this part sets red-first mode unsupported (as none) and no farm language, so red-first passes and every tier runs on this machine until python-red-first sets the checkout mode and python-farm-deps sets the farm language python; each of those parts updates the python row of the D1 test. D2 whole in internal/pythonimpact (new), wired as the python row's diff scope. D10 whole: py in shellguard's sourceFilePattern.
Delivers: gate.scoper: python validates and narrows a diff to the pytest test files its imports reach, Whole with a reason otherwise; a shell edit of a .py file is refused.
Exports: the scoper table row type and its lookup in gateslot; pythonimpact's lexer and Derive for a diff

## Scope

The part changes these packages:

- internal/gateslot (about 90 changed lines)
- internal/gatecli (about 300 changed lines)
- internal/buildcache (about 25 changed lines)
- internal/beamcli (about 10 changed lines)
- internal/pythonimpact (about 1000 changed lines)
- internal/shellguard (about 15 changed lines)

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - suffix-match-tier-dir-relative (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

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
- A tier0 shell guard test refuses a redirect into a `.py` file (D10).
