Fixed `TestEnforcement_FabricVocabulary/tree-scan`.

`internal/gatecli/junit_test.go` held a recorded pytest path containing the bare token `weft` (`python-real-pytest-weft`).
I replaced that path with `/home/user/rec2/suite/...` in the test string and in the two recordings that carry it, `collection-error.xml` and `passed.xml`.
Both sides still match.
The fix is committed as `fix: keep the bare weft token out of the pytest JUnit recordings' paths`.

`lym gate test --gate darn-write` now passes: tier1 ran 1288 tests with 0 failed, and guard tier0 ran 204 with 0 failed.

Not fixed, and not in the report:
- `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns` skipped because `uv` is not on PATH on the farm or this machine. This is the skip the test is meant to make, not a failure.
- That gate run lints no comments, so I did not run `lym loom lint-comments`.
