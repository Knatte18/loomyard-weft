# Test the Python farm path and JUnit reading against real pytest

The Python farm language landed without an integration round-trip test, and the JUnit recordings `gatecli` reads were rebuilt by hand instead of produced by pytest.
This change adds the round-trip test and replaces the hand-built recordings with real ones.
No production code changes; every edit is a test, a fixture or testdata under `internal/gatecli`.

## Farm round-trip test for a Python hub

`TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` in `farmpython_integration_linux_test.go` runs a Python hub's pytest tier, with a shared build step, twice, once locally and once on a test farm.

- The hub's `gate.build` is the command `docs/python-hub.md` documents, and the fixture's `uv.lock` holds pytest, its dependencies and one small wheel the test builds.
- The test reads its counts from the JUnit file the farm returns and requires the farm's record to match the local one: discovered, passed, failed and the failing test's name.
  It also checks the farm was sent exactly the locked packages.
- The test serves pytest and its wheels from a local package index it starts itself, so neither the lock, the builds nor the farm reach PyPI.
  The wheels are PyPI's own, unchanged, in `testdata/pythonwheels`; its `README.md` lists their SHA-256 sums.
- Where uv is missing, or has no managed CPython of version 3.11 or newer, the test skips and names what the machine lacks.
  Any other uv failure fails the test.
- The test sets the existing `ownCaches` field of `farmRig`, so wheels another server left behind cannot hide a missing dependency.
  `farmRig` gained a `listenerEnv` field so the listener a pairing starts is told where this machine's uv keeps its CPython.

## Real pytest recordings

- All four existing recordings (`passed.xml`, `failed.xml`, `collection-error.xml`, `no-tests.xml`) are recorded again from real pytest 9.1.1 runs; `sources.txt` no longer says they were rebuilt.
  The real output differs from the hand-built files in places: the second message line of `failed.xml` is indented, `collection-error.xml` carries an extra importlib frame, and `no-tests.xml` self-closes its `testsuite`.
- A new `class-parametrized.xml` records a failed parametrized method of a `Test` class under an inner rootdir (`app`, which holds its own `pytest.ini`), beside a same-named method in another module.
  The fixture suite grew `app/tests/test_halves.py` and `test_other_halves.py` for it, and `TestPytestJUnitContract` records it.
- `TestReadJUnitResults` gains a `ClassParametrized` row.
  `TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase` gains two rows over the same recording, which cover `junitNamesTest`'s class, parametrized-id and other-module matching:
  the failed case `[3]` names its method by node ID, and the same-named method in the other module is judged none.
- `copyPytestSuite` now uses `os.CopyFS`, since the suite has subdirectories.

## To check by hand

- The `CollectionError` row of `TestReadJUnitResults` pins strings from the machine that made the recording: a `/tmp/...` test directory and a `/home/.../uv/python/cpython-3.12.16-...` interpreter path.
  Check that the row holds on another machine or CPython, or that those lines should be matched more loosely.
- `ClassParametrized` pins `0x7b48edfaab70`, an object address from the recording.
  Check it is stable wherever the test reads the file, which it is as a fixed file but would not be for a re-recording.
- The farm round-trip test was not run to a pass on the machine that wrote it.
  Run `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` on a machine with uv and a uv-managed CPython 3.11 or newer.
- The recordings in `sources.txt` give their timestamps, hostname and absolute paths as pytest wrote them.
  Check that none of them should be scrubbed before they land.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
