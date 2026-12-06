---
round: 3
focus:
  - "internal/gatecli/junit_test.go, TestReadJUnitResults: does a tier0 row read testdata/junit/class-parametrized.xml and assert the discovered, passed and failed counts and the failing case's node name and kept lines, with the recording left unedited?"
  - "Every recording under internal/gatecli/testdata/junit/: does a tier0 test run readJUnitResults over each one, as PATTERN-test-stand-ins requires of a reader of an outside recording?"
  - "internal/gatecli/farmpython_integration_linux_test.go and _lym/landing/summary.md: does the Verification section state the run the farm round-trip test last passed in and that it skips without uv on PATH?"
---

The focus follows the open finding on the recording's reader test and the held farm test's summary text.
