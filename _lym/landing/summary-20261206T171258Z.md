# Python on the farm and in the gate, checked against real pytest output

The farm's python language and the gate's JUnit reading are now tested against real pytest and uv, not hand-built stand-ins.

## Real pytest JUnit recordings

- The four recordings under `internal/gatecli/testdata/junit` (`passed.xml`, `failed.xml`, `collection-error.xml`, `no-tests.xml`) were rebuilt by hand from pytest's output format.
  They are now the files that real pytest 9.1.1 runs wrote over the fixture suite, as `sources.txt` names.
  The real files differ from the rebuilt ones in two places that `TestReadJUnitResults` now expects:
  the collection error's traceback carries importlib's frames and the run's own path,
  and the failure message indents its second line, which the reader trims.
- A new recording, `class-parametrized.xml`, runs `app/tests` of the fixture suite.
  `app` holds its own `pytest.ini`, so it is the rootdir of a run started above it.
  The recording fails one parametrized case of `TestHalves.test_halves_evenly` in `test_halves.py`,
  and passes a method of the same class and name in `test_other_halves.py`.
- Two rows of `TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase` read it and cover `junitNamesTest`:
  a failed parametrized case of a class method names that method by its node id,
  and a failure of the same-named test in another module names no changed test, so the run judges none.
- `TestPytestJUnitContract` runs the new recording too.
  It now copies the fixture suite with its subdirectories.

## Tier1 farm round-trip test for a python hub

`TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` (`internal/gatecli/farmpython_integration_linux_test.go`) runs a python hub's tier on this machine and then on a test farm.
The tier is a shared-build pytest tier with `results: junit`.

- The fixture is a virtual uv project for Linux and CPython 3.11 or newer.
  It depends on `farmhalf`, a small wheel the test builds, and on pytest in its development group.
  Its test module holds one passing test that imports `farmhalf` and one failing test.
- An `httptest` simple index serves `farmhalf`, pytest and pytest's dependencies.
  So `uv lock`, the hub's build and the farm's wheel fetch never reach PyPI.
  The pytest wheels are PyPI's files, unchanged, under `testdata/pythonwheels`, with their SHA-256 in its README.
- The hub runs the `gate.build` command that `docs/python-hub.md` documents, which the test reads from the guide's fenced build block.
  So the test also checks the guide's command.
- The farm's record must name the farm and list every package the lock reaches as sent.
  Its counts and failed test must equal the local run's, and the gate reads both from the returned JUnit file.
- Without uv on PATH, or without a uv-managed CPython 3.11 or newer, the test skips and names what is missing.

To make the farm run reachable, the test does two things beyond the fixture:

- The listener provisions the CPython of the hub's anchor worktree's `.venv`, and in this hub that worktree is not the prime.
  So the test makes a `.venv` there with `uv venv` before it pairs the farm.
- A pairing runs with a home of its own, where `uv python dir` names no install.
  `farmRig` gains `listenerEnv`, through which the test passes the machine's `UV_PYTHON_INSTALL_DIR` to the listener.

The farm record's command joins the build step to the tier and names its own JUnit file, so the test does not compare it with the local record's.

## Design decisions

- The pytest wheels are committed, about 1.8 MB, pygments alone 1.25 MB, because the machine keeps no wheel files of its own:
  uv's cache stores unpacked wheels.
  pytest 9 needs pygments; an older pytest without it may not run on newer CPythons.
- `farmhalf` is built in the test with fixed timestamps rather than committed.
  Its content and RECORD stay readable in the source.
- The test carries no `//lym:only` marker.
  It builds no .NET project, and its uv steps run offline from the local index in seconds.

## Verification

- The new farm test ran on a machine with a uv-managed CPython 3.12.16 and uv 0.13.9.
  Each run found the next problem, which the commits fixed: the anchor's `.venv`, the listener's home, and the command comparison.
  The last run passed every assertion but the command comparison, which the last commit removes.
  The test has not run since that commit.
- The recording and call-test changes vet clean.
  On a machine without pytest for `python3`, the JUnit contract test skips.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
