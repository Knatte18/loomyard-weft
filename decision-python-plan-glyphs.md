## Goal

Python plans: quarry v0.5.0's Python glyphs in plan checks, citations and card scope

Takes: D9 whole, on the plan checks language-table-plan moves onto the language table: go.mod takes quarry v0.5.0, which ships the Python alphabet; the python row's plan group in internal/langtable/languages.yaml gains its glyph alphabet name as quarry spells it, its test-file patterns and a plan kind `python` (new); the `python` plan kind, declared in internal/langtable and registered in the plan kind registry, gives a Python plan its card seeds; the python row's card_as_diff turns false, and the python-test-files scope kind derives scope card from those seeds with pythonimpact's closure.
Delivers: A python plan's cards cite Python code by quarry's glyphs, pass the plan gate, and scope their gate runs by card.
Exports: the python row's plan group, the `python` plan kind and its registry entry, the python-test-files scope kind's card derivation

## Scope

The part changes these packages:

- go.mod (about 5 changed lines)
- internal/langtable (about 20 changed lines, languages.yaml's python row among them)
- the plan kind registry's package, internal/planparser or internal/planglyph as language-table-plan leaves it (about 150 changed lines)
- internal/gatecli (about 150 changed lines)
- docs (about 5 changed lines, docs/languages.md's plan kinds)

## Decisions

### D9 — Python plans on the language table, with quarry v0.5.0

quarry has tagged `v0.5.0`, whose glyph document, docs/glyph.md in the quarry repository, states its Python glyphs; lym's `go.mod` takes it.
`language-table-plan` moved every plan check, the citation check, the card seeds and the fixer cap's test files onto the language table's rows,
so a plan names a row, a check keyed by language reads the plan's row, and a row with no glyph alphabet has its glyph checks off.
This part fills in the python row's plan group and adds the one kind no existing kind covers:

- The python row names its glyph alphabet as quarry v0.5.0 spells it, so a `python` plan's glyph checks run, `.py` files count as Python evidence in the language-mismatch check,
  and the citation check tests `.py` paths and Python glyphs as it does `.go` and `.cs`.
- The python row names its test-file patterns, the files `internal/pythonimpact` reads as test files, so the plan checks and the fixer cap tell Python tests from source.
- A plan kind `python` (new), declared in `internal/langtable` beside `none`, `go` and `csharp` and registered in the plan kind registry, gives a Python plan its card seeds:
  the cards' target files and the files whose unit a glyph target names.
  It holds no Go toolchain or `func (` method check, so a Python `method` is checked by quarry's kind alone.
- The python row's `card_as_diff` turns false, and the `python-test-files` scope kind derives scope `card` from the card seeds with `internal/pythonimpact`'s closure, in place of the fallback to `diff`.

Bound: a re-sign compares heads only, since quarry predicts kind `method` for a def under a def where extraction says `function`.

Rationale: quarry owns the Python grammar and lym takes it as quarry exposes it; the language table holds what differs by language, so this part adds data and one kind.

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
- quarry's Python glyph grammar is taken as v0.5.0 states it, never worked around in lym (D9).

## Open risks

## Acceptance criteria

- A tier0 plan-validation test accepts a `python` plan whose cards cite `.py` files and Python glyphs, and flags a `.py` card under a `go` plan as a language mismatch.
- A tier0 test that the record citation check resolves a Python glyph.
- A tier0 test that card scope under the python scoper derives from the card seeds.
- A tier0 test that no Go `func (` check fires on a Python method.
- The plan kind registry's test covers `python`, and language-table-plan's test that every row's glyph alphabet name is one quarry implements passes with the python row's (D9).
