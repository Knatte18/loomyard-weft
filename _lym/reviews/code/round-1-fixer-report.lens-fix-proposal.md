```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 and F2 proposals, which the fixer applied as proposed.

No findings.

- **F1** (`finish` now also requires `r.pytest == nil` for its early return):
  - A pytest counter with no results file would reach `readInvocation("")` and turn exit 0 into 1, but I could not build that case.
  - `gateslot/tiers.go:345-346` refuses a `CounterPytest` tier unless `Results` is `junit`, so every pytest counter takes the `ResultsJUnit` branch of `startInvocationResults`.
  - That branch leaves `junitFile` empty only when `lymtemp.MkdirTemp` fails, which is the case the finding targets.
  - `finish` has one non-test caller, `tierrun.go:815`, and it passes the counter that `startInvocationResults` received at `tierrun.go:798`.
  - A vstest or other counter with both fields empty still returns early because `pytest` is nil, so nothing else changes.
  - The farm path at `farmattempt.go:511` builds its own results file and does not call `finish`.
  - `discard` is a no-op when `dir` is empty, so the added path leaves nothing behind.
- **F2** (the pytest version added to `sources.txt`):
  - The reviewer said `recordedExitCodes` reads only fields 0 to 2, so the edit breaks no reader.
  - I did not re-read it; the fields I read are unchanged and only the last field was edited.

Calls made (2 of 6, none writing; no throwaway repository created):
1. `grep -rn "pytestCounter{\|newPytestCounter\|ResultsJUnit" internal`: to find where a pytest counter can exist without a `results: junit` tier. My context lacked the validation in `gateslot` and the counter construction at `counters.go:171`.
2. `sed -n` over `farmattempt.go:240-262` and `farmattempt.go:505-520`, plus `grep` for `startInvocationResults` and `.finish(`: to confirm that the farm path and the other `finish` callers hold the same pairing. My context lacked those files.
