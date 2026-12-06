```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points, and checked that every goal point has a change that builds it.

**Decisions (goal points under `## Goal`; the record has no `Added after Discussion` entries)**
- G1: a tier1 farm round-trip test of a python hub. It runs a `shared_build` tier on a test farm with a uv-managed CPython, the `gate.build` that `docs/python-hub.md` documents, and a lock of one small wheel.
- G2: the test reads its counts from the JUnit file the farm returns.
- G3: the test serves pytest and its wheels from a local index it runs itself.
- G4: the test skips, naming what the machine lacks, when there is no uv-managed CPython.
- G5: a real pytest JUnit recording of a failed parametrized method of a Test class under an inner rootdir, beside a same-named test in another module.
- G6: the new files go under `testdata/junit` with their `sources.txt` lines, plus call-test rows covering `junitNamesTest`'s class, parametrized-id and other-module matching.
- G7: the four current recordings are recorded again from real pytest runs.

**Per change → decision**
- C1 `farmpython_integration_linux_test.go` (new test) → G1, G2, G3, G4.
  - The tier sets `shared_build: true`, the build command is read from the doc's build block, and `requireManagedPython` reaches a uv-managed CPython.
  - `farmhalf` is the one small wheel, `results: junit` gives the counts, `servePythonIndex` is the local index, and the skips name what is missing.
- C2 `farmRig.listenerEnv` in `farmrun_integration_linux_test.go:129-130,244` → forced by C1.
- C3 `testdata/pythonwheels/*.whl` and its README → forced by G3, since the local index needs pytest's wheels to serve.
- C4 `testdata/pytestsuite/app/{pytest.ini,tests/test_halves.py,tests/test_other_halves.py}` and `testdata/junit/class-parametrized.xml`, with its `sources.txt` line → G5, G6.
- C5 `junit_integration_test.go`: the `class-parametrized.xml` row in `pytestRecordings`, and `copyPytestSuite` switched to `os.CopyFS` → forced by C4, since the contract test must cover the new recording and its subdirectory.
- C6 `redfirstpython_integration_test.go`: rows `AFailedParametrizedCaseOfAClassMethodNamesTheMethodByNodeID` and `AFailureOfTheSameNamedTestInAnotherModuleJudgedNone` → G6.
  - Row 1 covers class and parametrized-id matching; row 2 covers other-module matching.
- C7 `passed.xml`, `failed.xml`, `collection-error.xml`, `no-tests.xml` and their `sources.txt` lines → G7.
- C8 the collection-error expectation in `junit_test.go:57-60` → forced by C7.
- C9 commit a4f207 rewrites the recorded path in `collection-error.xml`, `passed.xml` and `junit_test.go` → G7, but it departs from it (finding 1).

**Per decision → changes**
- G1: C1, C2, C3
- G2: C1
- G3: C1, C3
- G4: C1
- G5: C4
- G6: C4, C5, C6
- G7: C7, C8, C9

No change traces to no decision.
No decision lacks a change.

**Findings**

1. Severity MEDIUM, class `scope`. Location: `internal/gatecli/testdata/junit/collection-error.xml:1` and `internal/gatecli/testdata/junit/passed.xml:1`.
   - Summary: G7 asks that the four recordings be recorded again from real pytest runs. After the run, commit a4f207 replaced the recorded rootdir path by hand with `/home/user/rec2/suite/…`, so two of the four files are no longer what pytest wrote.
   - Two places say otherwise: `sources.txt` names only the pytest command and version, and the change description says "They are now the files that real pytest 9.1.1 runs wrote".
   - Evidence: `git show a4f207cb9`, where `junit_test.go:57` goes from `/home/knatte/Code/loomyard-LYMHUB/python-real-pytest-weft/.lym/scratch/rec2/suite/test_broken.py` to `/home/user/rec2/suite/test_broken.py`. Also diff piece 002 at `collection-error.xml:1` and `passed.xml:1`.
   - Fix: record those two files again from a real pytest run in a directory whose path carries no weft token, for example through `TestPytestJUnitContract -record-junit`, whose suite copy lies in a test temp dir. Then update the `junit_test.go` expectation to the recorded path instead of editing the recording.

I made no tool calls. Everything above came from the inherited context.
I created no throwaway repository.
