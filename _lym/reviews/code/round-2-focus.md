---
round: 2
focus:
  - "In `internal/gatecli/invocationresults.go`, check `invocationResults.finish` and `startInvocationResults`: does every path that leaves a pytest counter attached reach `readInvocation`, so an invocation that ran without a results file fails instead of passing with zero tests?"
  - "In `internal/gatecli/testdata/junit/sources.txt`, check that each recording's line names its command, date and pytest version, and that `recordedExitCodes` in `junit_integration_test.go` still reads the fields it expects."
---

Both entries cover code changed after round 1, which no fresh reviewer has seen.
