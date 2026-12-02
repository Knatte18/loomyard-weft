```yaml
lens: fix-claims
outcome: reported
```

fix-claims: checked each sentence the fix added or rewrote against the code at HEAD.

**1. [LOW] D6: no way to pick "un-narrowed Finalize records" from what the record holds**
- **Changed text:** D6, "one entry for every package whose newest un-narrowed Finalize records show it over 60 s, each with a ceiling the orch picks from those records alone".
- **Problem:** the sentence assumes a gate run record tells a narrowed `finalize` call from an un-narrowed one. Nothing confirms it does, and D5 adds no field that would.
- **Evidence:** `gateslot.RunRecord` (`internal/gateslot/runlog.go:65-80`) carries `GateKey`, `Command` and `ScopeForm`. Nothing confirms that any of them records `--diff` or `--tier0-base`, and grep found no writer that assigns `ScopeForm` in non-test `internal/gatecli` code.

**2. [LOW] D5: the narrowed call skips watch tests in tier0 only**
- **Changed text:** D5, "a narrowed call skips each `//lym:watch` test no changed file matches".
- **Problem:** this holds for `--diff`. For `--tier0-base` it holds in tier0 alone.
- **Evidence:** the `gates` comment in `internal/gateslot/template.yaml:18` says a `--tier0-base` call "runs tier0 over the diff ... and its other tiers whole". The exclusion is still sound, because tier0 is narrowed.

**3. [LOW] D4 acceptance criterion: no identifiable existing broad test of the queue-batch Finalize**
- **Changed text:** "in the existing broad tests of `verifytree.Verify`, the landing verify, Webster's verify gate and the queue-batch Finalize".
- **Problem:** no test file in `internal/landingshed` references `bisectBatch` or `gateChainCommit`, so "existing" is unconfirmed for that site.
- **Evidence:** batch-gate wording appears only in `finalize_test.go` and `publish_integration_test.go`, unconfirmed as bisection tests. Webster's tests exist (`internal/websterengine/verifygate_test.go`, `verifygate_integration_test.go`).

Claims that hold:
- `TestCacheOffFlag` is `-count=1` (`pool.go:504`), and the template's `test_cache` text matches.
- `warnUnknownKeys` names `lym config reconcile --layer default --apply` (`config.go:343`).
- `RunnerCrash` and `MemoryPressure` are set by `runnerCrashDetail` and `memoryPressureDetail` (`verify.go:477`, `verify.go:480`).
- Weaver's plan-level verify reruns and then hands off to its verify fixer (`weaverengine/verify.go:161-190`).
- Finalize narrows only through `overDiff`/`--diff` and `tier0Base` (`landingshed/verifygate.go:311-314`).
- A `Terminal` gate result exists (`landingshed/fixerrun.go:293`, `aheadalign.go:393`).

Tool calls:
- Grepped `overDiff`/`tier0Base` and looked for the record type and test files: needed to see how Finalize narrows and what tests exist.
- Grepped `RunRecord` and the batch tests: needed the record's fields.
- Grepped the `RunRecord` fields for diff, base, scope or key: needed to know whether narrowing is recorded.
- Read the `ScopeForm` lines and grepped batch tests: needed to confirm the record's fields and find the queue-batch tests.
- Grepped `leftOut`/batch-gate tests and `ScopeForm` writers: needed to know whether bisection tests exist and who writes `ScopeForm`.

I created no throwaway repositories.
