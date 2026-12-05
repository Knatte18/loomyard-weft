## Goal

Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope

Takes: D9 whole, built only once quarry tags v0.5.0 with the Python alphabet: go.mod takes quarry v0.5.0; plan language python and .py evidence in planparser's language-mismatch check; planglyph's method check for func ( limited to Go; loomshed's citation check testing .py paths and Python glyphs; Python card seeds; scope card under the python scoper deriving from the seeds with pythonimpact's closure in place of python-scoper's diff fallback; every .go- or .cs-keyed plan check it touches (planglyph's plangate, languagemismatch and resign, planparser's glyphref and validate, batcher's boundary, runplan's postbatch) reading a language table row. The record's D9 criterion describes the Sketch's run; this task's acceptance criteria are the ones D9's text names: a tier0 plan-validation test accepting a python plan whose cards cite .py files and Python glyphs and flagging a .py card under a go plan as a language mismatch; tests that the record citation check resolves a Python glyph and that card scope under the python scoper derives from the card seeds; a test that no Go func ( check fires on a Python method.
Delivers: A python plan's cards cite Python code by quarry's glyphs, pass the plan gate, and scope their gate runs by card.
Exports: the plan language table row for python

## Scope

The part changes these packages:

- go.mod (about 5 changed lines)
- internal/planglyph (about 250 changed lines)
- internal/planparser (about 250 changed lines)
- internal/loomshed (about 40 changed lines)
- internal/batcher (about 20 changed lines)
- internal/runplan (about 20 changed lines)
- internal/gatecli (about 150 changed lines)

## Decisions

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

## Acceptance criteria

- `Review:` this run builds none of D9's plan checks; D9's text names the criteria its own task will hold (D9).
