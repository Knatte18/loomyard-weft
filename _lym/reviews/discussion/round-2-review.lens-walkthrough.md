```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran each decision's mechanism end to end on one concrete case.

**Walkthrough list**
- **D1** (python row, `--scope own` and `--scope card`): both map to diff, and red-first's shared-build flag is false for python. Purpose met.
- **D2** (a change to `src/pkg/core.py`; `tests/test_core.py` holds `from pkg import core`; `tests/conftest.py` imports `pkg.util`): the suffix match names `src/pkg/core.py`, the closure adds the test file, and the conftest rule adds the tests below it. Purpose met.
- **D3 local** (a tier `.venv/bin/python -m pytest {targets} {args}`, `counter: pytest`): the gate puts `--junit-xml=&lt;tmp&gt;` at the front of `{args}`, reads the file, and judges exit 5 as zero tests. Purpose met.
- **D3 farm** (the same tier placed on a farm): the step "the farm renders `--junit-xml` with that path" gets no input it can render into. **Purpose not met** (W1).
- **D4 kept files** (tier `dir` is `.`, a changed `tests/helpers.py`, a changed `src/pkg/core.py`, a changed `pyproject.toml`): `tests/` is test-side, so the helper and `pyproject.toml` keep the head's text and `core.py` keeps the base's. Purpose met.
- **D4 shared build**: with request root set to the checkout (`run.go:129-130`), a `shared_build` tier reaches `buildsFirst` at `run.go:649`, and the row's flag stops it there. Purpose met.
- **D4 red** (a new `tests/test_core.py::test_bug` imports `pkg.core.new_name`, which only the head defines): the run ends at exit 4, not exit 1. **Purpose not met** (W2).
- **D5** (a `.venv` holding only the lock's packages, with `pythonpath = ["src"]`, both in the worktree and through the checkout's link): the interpreter path stays under the link, so `pyvenv.cfg` is found and `src` imports from the tree it runs in. Purpose met.
- **D6** (a hub whose listener runs in the prime, a task worktree with its own `.venv`): the farm never receives the toolchain the attempt names. **Purpose not met** (W3).
- **D7 markers** (a Windows-only `pywin32` under `sys_platform == 'win32'`): no dependency. Purpose met.
- **D7 optional edges**: lym includes them while the documented export leaves extras out, so lym only sends more than the install needs. Held.
- **D7 wheel filter** (a package whose only Linux wheel is `musllinux_1_2_x86_64`): the filter sends it, and the farm build fails. **Purpose not met** (W4).
- **D8, D9, D10**: D8 is a doc, D9 is not built in this run, and D10 adds a guard row. Nothing to run end to end. Held.

**Findings**

**W1 — MEDIUM, design, `_lym/discussion/decision-record.md#D3`.** This carries F1's farm route. The hub renders every command line before it sends the request, so the farm has no `{args}` to render `--junit-xml` into. The farm also makes the run's temp directory only when the run starts, so the hub cannot know that path when it renders.
- Evidence: `internal/gatecli/farmattempt.go:255` renders the line on the hub with `run.args` and sends `TierCommand{Line}` (`:260`). `internal/farmserve/runner.go:126` makes the temp directory at run time, and `:173-180` runs the sent lines unchanged.
- Fix: the hub renders `--junit-xml="$&lt;named variable&gt;"`, and the farm sets that variable among the run's final env to a path in its temp directory. State what a run with several invocations or a `gate.build` command does with the one file.

**W2 — BLOCKING, design, `_lym/discussion/decision-record.md#D4`.** This is on F2's changed hunk. Red-first passes node ids, so a test file that fails to import never ends at exit 1 as D4 says. Here is what pytest 9.1.1 does with `tests/test_core.py::test_bug`:
1. The module's collect failure is reported and its match is skipped (`_pytest/main.py:974-980`).
2. The argument is therefore listed as not found (`:1017-1019`).
3. `UsageError` is raised whether or not `--continue-on-collection-errors` is given (`:852-862`).
4. `wrap_session` sets exit 4 (`:331-333`), and the session-finish hook still runs (`:363-367`), so the JUnit XML is written with the collection error in it (`_pytest/junitxml.py:631-635`).

Three results follow:
- D4's sentence "so a collection error ends at exit 1" is false.
- The acceptance criterion "counts red at exit 1" cannot pass.
- D4's own two rules conflict on this case: "red is read from the XML first" makes it red, while "exit 4 with no judged test fails red-first" makes it a failure.

Fix: record the not-found path and exit 4 with the XML in Constraints. State that an error test case for a named test's file in the XML counts as red at any exit code, and that exit 4 with no XML file is the failure case. Correct the acceptance row to exit 4.

**W3 — MEDIUM, design, `_lym/discussion/decision-record.md#D6`.** This carries F8. I do not accept the rebuttal: the attempt does name the worktree's toolchain, but the toolchain's files only ever travel as the listener's start-up provision.
- The listener resolves that provision once, in the prime's anchor directory (`internal/gatecli/farm.go:139-144`), and it is the only toolchain it sends (`internal/farmlisten/provision.go:118-125`).
- The farm refuses a version it does not hold (`internal/farmserve/runner.go:233-236`), and its way-forward text says the next connection sends it. The next connection sends the anchor's toolchain again.
- `uv python find` in the prime finds the prime's own `.venv`, or any other interpreter when the prime has none. When the prime has no `.venv`, or its interpreter differs from the task worktree's in patch version or is a system Python, every attempt ends with no verdict (`farmattempt.go:551-552`) and runs again locally (`farmroute.go:423-424`).
- The farm acceptance criterion would not catch this, since its listener and worktree are presumably the same tree.

Fix: name where the listener resolves the python toolchain and what the prime must hold for it to match, for example a `.venv` from `gate.build` in the prime. Alternatively, make the listener send the toolchain an attempt names.

**W4 — MEDIUM, design, `_lym/discussion/decision-record.md#D7`.** This is on F7's changed hunk.
- "A Linux tag of the hub machine's architecture" admits `musllinux_*` and plain `linux_*` tags, which a glibc uv-managed CPython cannot install. A package whose only Linux wheel is musllinux counts as sendable, the farm's offline install fails, and the farm build fails with a verdict. `farmRerunCause` (`internal/gatecli/farmroute.go:422-438`) has no build-failure case, so the tier fails on the farm instead of running locally.
- The filter is also silent that each of a wheel name's three components can be a dot-joined set, such as `manylinux_2_17_x86_64.manylinux2014_x86_64`.

Fix: limit the platform tag to `manylinux*` of the architecture, and state that a component fits when any member of its set fits.

**Tool calls**
1. A grep of `_pytest/junitxml.py` for `pytest_collectreport` and `pytest_sessionfinish`. My context held `main.py`'s not-found path but not whether the JUnit plugin records that collect error and writes the file on a `UsageError` exit.

I created no throwaway repository.
