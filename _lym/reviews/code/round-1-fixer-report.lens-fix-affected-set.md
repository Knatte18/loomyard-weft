```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F1: `finish` has one caller, `internal/gatecli/tierrun.go:815`, which reaches it through `startInvocationResults` at line 798. The only paths that leave `dir` and `junitFile` empty for a pytest counter are the failed `lymtemp.MkdirTemp` in the `ResultsJUnit` branch and a tier with no results mode. A tier with no results mode never builds a pytest counter that reads a file. The new `r.pytest == nil` guard covers the failed-`MkdirTemp` path, and vstest and other counters still take the early return.
- F2: all 4 lines of `sources.txt` carry `pytest 9.1.1`, and they match the 4 recordings in `testdata/junit/`.

Calls:
1. `grep` for `.finish(` and `startInvocationResults(`: my context lacked the full caller set of `finish` outside `invocationresults.go`.
2. `grep -c`, `wc -l` and `ls` on `testdata/junit`: my context lacked the recording list and per-line coverage of the version string.

I created no throwaway repositories.
