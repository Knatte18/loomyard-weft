## Goal

The python farm toolchain, and a local run for any worktree toolchain the farm does not hold

Takes: D6 but its sentence that a hub whose scoper is python runs that language, which python-farm-deps builds with D7: farmwire's python language with the program list python3 and uv read whole by farmPrograms and the tool-skip check; the python hub row resolving uv python find through uv python dir, the hub-side seam for extra files carrying uv into the distribution's bin, the version form <CPython>+uv<uv>; the farm-side python row with UV_OFFLINE, UV_FIND_LINKS at the python dependency root's wheel directory (filled by python-farm-deps), UV_PYTHON and UV_CACHE_DIR; for every language, the listener's state record of provisioned and farm-held toolchains rewritten on each hello, the local run before sending when the worktree toolchain is none of them with both versions and the way forward, the missing .venv line, and the listener drain on a changed anchor toolchain. Until python-farm-deps lands, python reaches the farm only through gate.farm.toolchains, which D6 sends with no dependencies.
Delivers: gate.farm.toolchains may name python; any language's worktree toolchain that the farm neither holds nor is provisioned runs on this machine with a named way forward; a rebuilt anchor toolchain drains the listener.
Exports: farmwire.LanguagePython, the python hub and farm rows, the provisioned-toolchain fields of farmlisten.State

## Scope

The part changes these packages:

- internal/farmwire (about 80 changed lines)
- internal/farmlisten (about 450 changed lines)
- internal/farmserve (about 200 changed lines)
- internal/gatecli (about 450 changed lines)

## Decisions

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

- A tier0 test pins D6's toolchain choice: a `.venv` interpreter linked into an install under `uv python dir` resolves to that install, with uv carried in its `bin`; one outside it fails the resolution, and the attempt runs locally naming the reason;
  python's program list holds `python3` and `uv`; the version reads `3.12.7+uv0.13.9` for CPython 3.12.7 and uv 0.13.9;
  a worktree toolchain that is neither the listener's provisioned one nor one the farm holds keeps the run on this machine, naming both versions and the way forward;
  a changed anchor toolchain drains the listener.
