## Goal

The pytest counter reads JUnit XML results, on this machine and returned from the farm

Takes: D3 whole: counter pytest with results junit and {args} in gateslot's tier validation; the gate's --junit-xml word at the front of {args} and the refusal of the call's own --junit-xml/--junitxml (beside trx.go's vstest handling in gatecli); exit 5 judged as 0 with zero tests; the farm request field asking for the file, the hub-rendered --junit-xml="$LYM_JUNIT_FILE" word with the variable's name one farmwire constant, the farm setting it in the run's final env, results-chunk frames of at most MaxChunkBytes ahead of the RunResult, the 32 MiB cap, farmBar keeping a multi-invocation junit tier local, and no verdict for a missing or oversize file.
Delivers: A tier with counter: pytest and results: junit counts pytest runs from the JUnit file, on this machine or on the farm.
Exports: the JUnit XML reader and the pytest counter in gatecli, a way for a caller to give the gate's --junit-xml its own file and keep it after counting (python-red-first uses it), farmwire's JUnit variable constant, results-chunk frame and request field

## Scope

The part changes these packages:

- internal/gateslot (about 60 changed lines)
- internal/gatecli (about 750 changed lines)
- internal/farmwire (about 200 changed lines)
- internal/farmserve (about 300 changed lines)

## Decisions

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

### Added after Discussion (parent, 2026-12-05): Batch 05 builds card 6's farm side, since card 7's test needs it

Decision: Card 7 (07-farm-results-relay)'s tier1 subtest TestSocketWithAFarm/AResultsFileReachesTheOutputAsChunksBeforeTheResult needs card 6 (06-farm-results-send): internal/farmserve setting LYM_JUNIT_FILE and sending results chunks. The weaver implements card 6's farm side now, in batch 05, to card 6's own spec, so batch 05's verify can go green. Batch 06 finds card 6 built, checks it against its card, and does only what is left of it and card 8.

Rationale: A plan ordering slip; building card 6 early to its own spec costs less than a re-plan.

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
  - pytest-no-results-file-passes (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A tier0 test pins D3's counter over recorded JUnit XML files: counts, a failed test, a collection error counted as a failure, exit code 5 judged a zero-test pass by the gate's verdict and the green record, a missing XML file failing the tier, and a refused own `--junit-xml` word;
  a JUnit file sent back in results-chunk frames ahead of the run's result is counted as a local one, the farm command line carries the JUnit variable while the build command does not,
  a `results: junit` tier with two invocations stays on this machine, and a farm attempt whose file is missing or over 32 MiB has no verdict.
- A tier1 contract test runs a real pytest over a small fixture suite and compares the counts and failures the counter reads with the recorded files' (D3); it skips when `python3` or pytest is not on PATH.
