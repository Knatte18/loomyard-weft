## Goal

```markdown
## Seen (2026-12-04, landing-lock-rerun-waste Finalize, verify-6 and verify-7 on farm:septim)

Four tests fail only when a whole landing tier runs on the farm; all pass on Neve on the same head:

- `internal/proc` `TestRunMemoryCapped`: the child exits with status 2 inside the cap.
- `internal/gitkit` `TestRunDirectory_HoldsEveryTempFileAndIsGoneAfterTheRun`
  and `internal/tmuxkit` `TestSetEnv/temp_directory_lands_under_TMPDIR`:
  `t.TempDir` lands in the farm's run directory, not under the test's own TMPDIR.
- `internal/gaterun` `TestRunAttempt/CallerCancelEndsTheAttempt`: a leftover process.
- `internal/testcover` `TestRunAlone/MemoryCapped` fails the same way as `TestRunMemoryCapped`.

They fail on every farm run since 06:44Z, for every branch.

## Cause found for the temp-directory failures

farmserve's `goLanguage.runSettings` sets `GOTMPDIR` to the run's temp directory,
and Go 1.26's `t.TempDir` prefers `GOTMPDIR` over `TMPDIR`, so a test that sets `TMPDIR` to steer `t.TempDir` is ignored on the farm.
The memory-cap failure, a child exiting with status 2 inside its cap, is not diagnosed.

Until they pass on the farm, the hub's gate config holds tier2 at `farm: false`, so the landing gate's tier2 runs on Neve;
the orch sets it back once this task lands.

## Aim (operator, 2026-12-04)

Everything runs on the farm and passes there, as it does locally.

## Idea

- Run tier0, tier1 and tier2 whole, over every package, with `--host farm`, and list every test that fails or skips there but passes locally.
- Find in each case what the farm's run environment sets differently from a local tier run (TMPDIR, the memory cap's cgroup, process reaping, users),
  and fix the farm's environment where it differs from a local run, or the test where it assumes the local one.
- A difference the farm cannot remove becomes a skip naming it, never a silent pass.
- Prove it with the same whole runs on the farm, every failure gone, and put both lists in the change description.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Measurement calls

Decision: Allowed, one at a time in the foreground: (A) the three whole --host farm runs (tier 0, 1, 2) on the base head; locally only the whole tier 0 run, since Neve is overloaded and every landing gate today already ran tier 1 and 2 locally with only load timeouts failing; compare each test failing on the farm by a targeted --host local call on its package instead. (B) up to 6 targeted farm calls on single packages with -- -run <test> -v. (C) the three whole --host farm runs as proof. At most 15 calls. --host farm overrides the hub's tier2 farm: false; that is intended.

Rationale: Farm runs load Septim, not Neve; whole local tier 1 and 2 runs would cost Neve about 10 minutes of heavy load each for a list the landing gates already give.

### Added after Discussion (arbiter, 2026-12-04): No test seam for the cancel that races the tied handle's store

Decision: The group kill in internal/gaterun/child.go RunTiedChild's cmd.Cancel, taken when a cancel comes after proc.StartTied returns and before tied.Store, gets no deterministic test. TestRunAttempt/CallerCancelEndsTheAttempt stays the only row reaching it, and only under load. No round adds a hook to reach that window.

Rationale: The window is a few instructions between StartTied's return and tied.Store inside RunTiedChild's own start closure, so a test can enter it only through a hook in that production file. PATTERN-test-only-code keeps a function only tests call out of a production file. The fix's evidence is the loaded farm run that left a marked process before the fix (10.07 s), which the change description records.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1; answered since by: No test seam for the cancel that races the tied handle's store)
  - F5 (class decision, severity LOW, open in rounds 1; answered since by: No test seam for the cancel that races the tied handle's store)
  - F6 (class decision, severity LOW, open in rounds 1; answered since by: No test seam for the cancel that races the tied handle's store)
  - farm-after-runs-incomplete-proof (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
