```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to a goal point or added decision, and flags changes with no source and decisions with no change.

**Per change:**
- **C1: `t.Parallel` added to the 12 top-level tier2 smoke and integration tests.** Files: `smoke_test.go`, `smoke_bootstrapwiring_test.go`, `smoke_gate_test.go`, `smoke_driverstrand_test.go`, `smoke_attachprobe_test.go` (3 tests), `smoke_starttail_test.go` (2 tests), `smoke_resumearming_test.go`, `integration_driverbootstrap_test.go`. Traces to G2, "mark top-level tests parallel where they share no process-wide state".
- **C2: `TestSmokeStart_NeverAttachesAndAddsNoOperatorStrand` passes `TMUX` through `startOK`'s `extraEnv` instead of `t.Setenv`.** Forced by C1, since `t.Setenv` rules out `t.Parallel`.
- **C3: `t.Parallel` added to the tier0 guard `TestDriverChoiceSingleSiteInvariant_OnlyLoomcliReadsTheSeedDriverField`.** Traces to G2. The tier2 gate runs `LYM_TEST_TIER: 0-2` (`_bolt/_lym/config/gate.yaml:31`), so tier0 serial tests are part of the tier2 run's serial tail.

**Per decision:**
- **G1, measure which tests make up the serial tail:** built in the change description, not in code. The summary names the tail tests with their times, and the gate logs confirm 99.4 s → 67.8 s wall and 92.7 s → 55.8 s package time (`20261130T201727Z-tier2-451418.json`, `20261130T202048Z-tier2-911637.json`).
- **G2, mark parallel where no process-wide state:** C1, C3 and C2 build it, but only in part. See finding 1.
- **G3, cut git spawns in the serial tests:** no change builds it. The summary declines it because the remaining serial tests sum to 4.0 s. See finding 2.
- **G4, split into packages only if a measurement shows it moves the wall:** honoured. No split, and the summary gives the measured reason.
- **G5, `internal/fabricengine`'s tail is its own task:** honoured. The diff does not touch it.
- **A1, added decision on measurement calls:** built. There is one tier2 run of `./internal/loomcli -count=1` on the base and one after, and the summary says the figures come from single runs. The third tier2 run at 21:22 is the verify gate over five packages, not a measurement call.

**Findings:**

1. **LOW, class `scope`, `internal/loomcli/bootstrap_test.go:38`:** G2 is only partly built. Many top-level tier0 tests still lack `t.Parallel` and touch no process-wide state, for example `TestMustSpawnDriver`, a pure table over `mustSpawnDriver`. Others are `TestResolveDriverStrandAction`, `TestDispositionForHandshake`, `TestResolveRecipe` and the rest of the serial list in this round's survey. They run in the tier2 run's serial phase (tier range `0-2`). Two things show they don't belong to the categories the summary says stay serial. First, none carries a comment naming process state, which `pattern/PATTERN-test-speed.md:232-233` requires of a serial test. Second, the summary's "What stays serial" (`_lym/landing/summary.md:46-49`) names only the cobra test and the `t.Setenv` tests. Their summed cost is small (4.0 s by the summary's figure), which is why this is LOW. Evidence: `internal/loomcli/bootstrap_test.go:38-63`, `pattern/PATTERN-test-speed.md:232`.
2. **LOW, class `scope`, `internal/loomcli` (the remaining serial tests):** the board entry's Idea asks to "cut git spawns in the serial ones", and no change does this. The summary gives a measured reason: the serial tests left after the change sum to 4.0 s (`_lym/landing/summary.md:49`). That makes the omission a justified judgement, not silent missing scope, so it needs only a ruling. Evidence: `_lym/discussion/decision-record.md:17`, `_lym/landing/summary.md:49`.

No changes trace to nothing.

Tool calls: none. Everything this lens needed was already in the inherited context.
