## Goal

A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language

Takes: D7 whole, as a dependency kind `uv-lock` (new) declared in internal/langtable, registered on both farm sides and named in the python row's farm block in place of `none`: a TOML library in go.mod, the uv.lock reader of version 1, marker evaluation for Linux, the hub's architecture and the toolchain's CPython, registry dependencies reachable over true edges, the farm's flat wheel directory with one marker file per held name and version written after its wheels, UV_FIND_LINKS at that directory in a python run's settings, wheel fetch from the lock's URLs checked against sha256, the three-tag wheel filter, and the farm route keeping python tiers local naming a git source, an unsendable dependency, a lock version other than 1 or no readable uv.lock. docs/python-hub.md (new) is created with its gate.build section holding the build command D7 names, which the tier1 farm test runs; python-hub-docs writes the rest.
Delivers: A python hub's tiers run on the farm with its toolchain and wheels sent, offline, and stay on this machine with a named reason when the lock cannot be sent.
Exports: the `uv-lock` dependency kind: its uv.lock reader and wheel filter in farmlisten, its held-file layout in farmwire, its cache walker in farmserve; the gate.build command line in docs/python-hub.md

## Scope

The part changes these packages:

- go.mod (about 5 changed lines)
- internal/langtable (about 15 changed lines, languages.yaml's python row among them)
- internal/farmlisten (about 900 changed lines)
- internal/farmwire (about 60 changed lines)
- internal/farmserve (about 150 changed lines)
- internal/gatecli (about 400 changed lines)
- docs (about 35 changed lines, docs/languages.md's dependency kinds among them)

## Decisions

### D6 — The python farm language and its toolchain (built by python-farm-toolchain)

`python-farm-toolchain` gave the python row a farm block with the toolchain kind `uv-python` and the dependency kind `none`,
so a python hub already runs the python farm language and sends its uv-managed CPython, with uv in its `bin`, from the anchor worktree's `.venv`.
A run's settings hold `UV_OFFLINE=1`, `UV_PYTHON` and `UV_CACHE_DIR`; this part adds `UV_FIND_LINKS`.
A uv-managed CPython that does not run from the farm's toolchain directory, or a `.venv` that does not run from a kept build's copy, fails the farm's tier at `gate.build` or its first command,
and `beam.gate_host: local` or each python tier's `farm: false` keeps the tiers on this machine (Open risks).

### D7 — The python farm dependencies

D7 is the dependency kind `uv-lock` (new), declared in `internal/langtable` beside `none`, `go-sum` and `nuget-lock`, and named in the python row's farm block in place of `none`.
Its held-file layout sits in `internal/farmwire/dependency.go`, its hub-side reader and archive in `internal/farmlisten`, and its server-side cache walker in `internal/farmserve`,
each in its concern's registry as the existing dependency kinds are.
`UV_FIND_LINKS` set to the farm's wheel directory joins a python run's settings.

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

- `uv.lock`'s format is uv's own; a uv release that bumps its `version` keeps Python runs local until lym reads the new version.
- No uv document states that a uv-managed CPython runs from a directory other than the one it was installed in, as the farm's toolchain directory is;
  "self-contained, highly-portable" is the nearest sentence (Constraints).
  Observing it needs a Python run, which `shuttle.deny_python` refuses in the session writing this record.
  The design accepts the risk, with its cost in D6's bound, and the tier1 farm test observes the fact on a farm;
  the operator can observe it sooner by setting `shuttle.deny_python: false` for one run that copies a managed CPython and a `.venv` made from it elsewhere and runs the copy.

## Acceptance criteria

- The farm's existing dependency kind registry tests cover `uv-lock`, and the shipped table's python row names it.
- A tier0 test pins D7's lock reading and wheel choice over a recorded `uv.lock`: registry packages become dependencies, the project and editable sources do not, a git source keeps the run local,
  a Windows-only package, a package reached only through it and a second version under a fork marker for another Python version are no dependency,
  and the tag filter keeps only the fitting wheels, a `cp39-abi3` Linux wheel among them on a `cp312` toolchain.
- A tier1 farm test, beside the .NET farm test, runs a Python hub's `shared_build` tier on a test farm with a uv-managed CPython and a lock of one small pure-Python wheel, using the build command `docs/python-hub.md` (new) documents:
  the toolchain and the wheel are sent, the build installs offline, the tier passes with its counts read from the JUnit file the farm returned,
  and a second tier run of the same call starts from the kept build copied into its own run directory and passes, which shows the `.venv` runs from another directory (D3, D5, D6, D7);
  it skips when `uv` is not on PATH or `uv python list --only-installed` lists no uv-managed CPython.
