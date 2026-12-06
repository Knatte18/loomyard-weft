```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes on concrete inputs, including failure paths. Two LOW findings, nothing BLOCKING.

**Per function or branch: the case I ran, and the result**

- `farmPythonFixture`: a virtual project with no build-system, `requires-python >=3.11`, Linux only. The lock leaves out exceptiongroup, tomli and colorama, so the six packages in `farmPythonPackages` are reached. Correct.
- `buildFarmHalfWheel`: RECORD lines are `path,sha256=<base64url, no padding>,size`, then `RECORD,,`. METADATA 2.1 carries Name and Version, and timestamps are fixed. Correct.
- `servePythonIndex`, project page: request `/simple/Pygments/` against wheel `pygments-2.21.0-…`. The name is cut at the first `-` and normalized on both sides, so it matches. An unknown project gets a 404 and an empty page is never served. Correct.
- `servePythonIndex`, file handler: a missing file gets a 404, a known file gets ServeContent. Correct.
- `normalizedProject`: `Foo__Bar.baz` → `foo-bar-baz`, and `""` → `""`. Correct.
- `farmPythonWheels`: with an empty glob only `farmhalf` is served, and `uv lock` then fails with a Fatalf that carries uv's stderr. A read error goes to Fatal. Correct.
- `pythonHubBuildCommand`: against `docs/python-hub.md:54-59` the opening matches and the block parses to the command. With no block, `found` and `closed` are false and the test fails, naming the missing block. With YAML that has no command, it fails naming the missing command. The command holds no `"`, so the flow value `{command: "…"}` stays valid. Correct.
- `requireManagedPython`: on success it trims the path. On failure it skips naming a missing managed CPython, but it does so on every error. See finding 1.
- The test's uv steps: lock in the prime; venv in the anchor (UV_PYTHON pins the managed CPython); `uv python dir` passed as UV_PYTHON_INSTALL_DIR. The listener runs `uv python dir` itself (`internal/farmlisten/language.go:191`), so the variable reaches the right call. Correct.
- Cleanup order: the UV_CACHE_DIR TempDir is registered after `newFarmRig`, so it is removed before `endListener`. The listener's only uv call is `uv python dir`, which writes no cache, so the removal does not race. Correct.
- `gate` closure: a local run with a failing test gives exit 1 and a record. A refusal that exits 1 before any run record exists hits `records[len(records)-1]` on an empty slice and panics. See finding 2. On the farm call, a refusal with no new record returns the local record, and the `farm.Host` check reports it. Correct.
- SentDependencies parsing: `name@version` (`internal/gatecli/farmattempt.go:690`), cut at `@` and sorted. Correct.
- Farm-versus-local comparison: RunDir, counts and failures are compared; the command is left out on purpose. Correct.
- `farmRig.pair`: with a nil `listenerEnv`, `slices.Concat` gives the same env as the base code. With the entries set, they are appended last, so they override. Correct.
- `copyPytestSuite` via `os.CopyFS`: the destination TempDir is empty, nested dirs are copied, and errors go to Fatal. Correct.
- Contract row `class-parametrized.xml` with args `app/tests`: `app/pytest.ini` makes `app` the rootdir, and classnames come out as `tests.test_halves.TestHalves`, matching the recording. Correct.
- `TestReadJUnitResults` collection-error row: the caret count equals the length of `_bootstrap._gcd_import(name[level:], package, level)`, which is 52. Correct.
- Red-first row `AFailedParametrizedCaseOfAClassMethodNamesTheMethodByNodeID`: the failure `tests.test_halves.TestHalves.test_halves_evenly[3]`, with the bracket part dropped, is a dotted suffix of `app.tests.test_halves.TestHalves.test_halves_evenly` and at least as long as its own path. `judgePythonRedFirst` (`redfirstpython.go:275`) then returns red and exit 0, and the node id is right. Correct.
- Red-first row `AFailureOfTheSameNamedTestInAnotherModuleJudgedNone`: the failure is no suffix of `app.tests.test_other_halves.…`, so nothing is red. Exit 1 gives unjudged, "judged none of", exit 1 (`redfirstpython.go:288`). Correct.

**Findings**

1. LOW · design · `internal/gatecli/farmpython_integration_linux_test.go:198-206`
   `requireManagedPython` skips on any failure of `uv python find --managed-python`, always saying the machine has no uv-managed CPython. A uv too old for the flag, or a broken uv, gets the same skip, and uv's stderr is thrown away, so the skip names the wrong missing prerequisite.
   Evidence: `out, err := cmd.Output(); if err != nil { t.Skipf("this machine has no uv-managed CPython …") }`.
2. LOW · design · `internal/gatecli/farmpython_integration_linux_test.go:248-256`
   The `gate` closure takes `records[len(records)-1]` without checking that a record exists. On the first, local call, a gate that exits 1 before writing any run record (a refusal, or a build that fails before the run) panics with index out of range instead of reporting the gate's output.
   Evidence: `if err != nil || code != 1 {…}; records := rig.records(t); return out, records[len(records)-1]`.

**Tool calls**

1. Grep of `internal/gatecli/redfirstpython.go` for the judging code: to see how a mixed pass and fail of a parametrized test is judged, which my context lacked.
2. Read of `redfirstpython.go:255-294`: the body of `judgePythonRedFirst`, which my context lacked.
3. Grep of `internal/` for the listener's uv use and the SentDependencies format: to check the cleanup order and the `@` parsing, neither of which my context held.

I created no throwaway repositories.
