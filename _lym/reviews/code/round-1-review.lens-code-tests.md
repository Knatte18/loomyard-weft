```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that pins it, and flag narrow tests that a broad test could hold.

**Per critical behaviour, the test that pins it**

- **Production behaviour added or fixed:** none. The range changes only `_test.go` files, `testdata` and one test helper (`copyPytestSuite`), so no production behaviour that could land wrong code, lose data or corrupt a record or run state is new or fixed here.
- **`copyPytestSuite` now copies subdirectories (`os.CopyFS`):** pinned by `TestPytestJUnitContract`'s new `class-parametrized.xml` row. With a top-level-only copy, pytest would find no `app/tests` and the row's counts would not match. That is test support, not a critical behaviour.
- **`junitNamesTest` matching a parametrized case of a class method by node id:** pinned by the new `TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase` row `AFailedParametrizedCaseOfAClassMethodNamesTheMethodByNodeID` (`redfirstpython_integration_test.go:199-203`). It reads the real `class-parametrized.xml`, whose failing case has classname `tests.test_halves.TestHalves` and name `test_halves_evenly[3]`.
- **`junitNamesTest` not matching a same-named test in another module:** pinned by the new row `AFailureOfTheSameNamedTestInAnotherModuleJudgedNone` (`redfirstpython_integration_test.go:204-209`). If the matcher ignored the module, the `test_halves` failure would name the changed `test_other_halves` method, and the call would exit 0 instead of 1 with "judged none of".
- **The reader on real pytest output (counts, failures, the collection-error traceback lines):** pinned by `TestReadJUnitResults` (`junit_test.go:54-66`). It covers all four re-recorded files, and the `CollectionError` row now asserts the real importlib frames, which is stricter than before.
- **The python farm round-trip (counts from the returned JUnit file, packages sent, run on the farm):** pinned by the new `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` (`farmpython_integration_linux_test.go:209-293`). The test is new, so dropping the command comparison is not a loosened check of a test that exists at the base.

**Narrow tests a broad test could hold:** none.

- The two red-first cases and the contract case were added as rows of their existing table tests, not as new tests.
- The one new top-level test is the farm round-trip. It needs its own fixture, a uv toolchain, a local index and `ownCaches`, which no existing farm test's flow covers. `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` builds a .NET project and carries `//lym:only upkeep`, so folding the python flow into it would tie the python check to the upkeep key.

**Findings:** none.

Tool calls: none. Throwaway repositories created: none.
