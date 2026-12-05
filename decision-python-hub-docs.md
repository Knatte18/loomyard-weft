## Goal

docs/python-hub.md and the python lines of docs/gate-farm.md

Takes: D8 whole, completing the docs/python-hub.md that python-farm-deps creates with its gate.build section, and D5's documented setup: one .venv per worktree made by gate.build with uv venv --relocatable and the lock's export without the project, pytest's pythonpath, tiers running .venv/bin/python -m pytest with shared_build: true, pytest as the one runner; docs/gate-farm.md's python language, toolchain, wheel dependencies and what keeps a run local; the language table's python row named wherever the docs describe python's settings, and python's line in docs/languages.md.
Delivers: An operator can set up a python hub, its gate, red-first and farm, from docs/python-hub.md.
Exports: docs/python-hub.md

## Scope

The part changes these packages:

- docs (about 320 changed lines)

## Decisions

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

### D8 — The Python hub setup doc

`docs/python-hub.md` (new) sits beside `docs/dotnet-hub.md` and describes a Python hub's setup:

- `gate.scoper: python`, which names the language table's python row (`docs/languages.md`), and what D2 narrows and when it runs whole, with its bound.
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
Where either doc describes a setting the python row holds, such as its red-first, toolchain or dependency kind, it names the row rather than restating its facts,
and `docs/languages.md` gains python's line pointing to `docs/python-hub.md`.

Rationale: the operator asked for a documented setup; the hub's config stays the operator's to apply.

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

- `Review:` `docs/python-hub.md` (new) states each point D8 lists, D5's setup among them, and `docs/gate-farm.md` names the python language, its toolchain, its wheel dependencies and what keeps a run local (D5, D8).
