```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F1 (`driverRunMatcher`, `filingRunsInFlight`, `triageNotes`, its callers and the test).

LOW: `internal/beamcli/dobbytriage.go`, `filingRunsInFlight`, the new `reads.Fail(filer.Slug, "beamcli: the profile of the run that filed a note does not read, ...")` branch. The profile failure shares the key `filer.Slug` with the run-read failure, and the branch for a driver filer with no run status never calls `Recover`.
- **Concrete case, done filer:** the filer names no profile and the profiles file does not parse, so `Fail` opens an episode. The file is then fixed, the name resolves to `driver` and the task has no run status, so `inFlight=false` with no `Recover`. The episode stays open, and a later profile failure logs only at Debug (`internal/logger/episode.go:49-50`).
- **Concrete case, live filer:** a profile failure is followed by a tick whose profile reads but whose run records do not. That new run-read failure is also demoted to Debug, under an episode opened by a different error.
- **Effect:** logging only. The notes' `FiledByRun` and `FilerInFlight` values are correct.

No other findings:
- `driverRunMatcher` gives the right answer for an explicit profile, the recipe's default and `defaultRecipe`, and passes on `Load` and `Default` errors.
- The changed signatures of `triageNotes` and `filingRunsInFlight` have only the callers in `hubTriageDeps` and the test, and the gate built and passed them.
- The test fails with the non-driver filter removed (`plain-followup`) and with the default fallback broken (`remote-followup`).

Tool calls: one `grep` of `internal/logger/episode.go`, to read the `Fail` and `Recover` semantics, which my context did not hold. I created no throwaway repositories.
