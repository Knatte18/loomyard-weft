```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Task: check that the F1 and F2 change set agrees with its surroundings.

- **F1 (`invocationResults.finish`):** the new `r.pytest == nil` condition matches the `startInvocationResults` doc comment, "a pytest run fails for want of a results file". It also matches the `finish` doc comment: a zero value has no pytest counter, so it still only returns the exit code. A vstest invocation whose temp directory failed still returns early, as the doc says. The path it now reaches, `readInvocation` with an empty path, is the unread-file branch in `pytestcounter.go:51-55`, which turns exit 0 or 5 into 1.
- **F2 (`sources.txt`):** the recorder in `junit_integration_test.go` writes the output of `pytest --version` as the fifth field (lines 60-64 and 102), which reads `pytest <version>`. The new `pytest 9.1.1, rebuilt without a pytest run, ...` field has the same shape. It adds no ` | `, so the reader's five-field check at line 155 still holds, and `recordedExitCodes` reads only fields 0 to 2. A later `-record-junit` run overwrites the whole file with the real version, which is the intended behaviour for a rebuilt stand-in.

Tool calls, 4:
1. `grep` for readers of `sources.txt` and callers of `finish`. My context lacked any search for other readers or callers.
2. `grep` for the recorder's version handling in `junit_integration_test.go`. My context lacked that file.
3. `Read` of lines 84-108 of `junit_integration_test.go`. My context lacked how the recorder writes the sources lines.
4. `grep` for `version` in the same file. My context lacked the source of the version string.

I created no throwaway repositories.
