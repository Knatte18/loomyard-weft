## Goal

```markdown
Two changes to tests, both from `docs/research/farm-new-cpu-gate-times.md`.

## Fill the farm tests' toolchain directory in advance

`internal/gatecli` runs for 38 s of a 52 to 54 s lone gate on Septim and so bounds it; in a pair of gates it takes 57 to 61 s, against its budget of 60 s.
The report's section "What `internal/gatecli` waits for" gives the cause:
the farms of one test run share a toolchain directory, and the first of them must fill it before any run starts.
The farm tests hold their units of the package's heavy-tree limit meanwhile, so every test behind them waits as well.

- Give the farms of a test run a toolchain directory that is filled before the first farm starts,
  such as by links to the installed Go, with real files and no stand-in for the toolchain.
- One test still sends a toolchain to a farm for real, so that path keeps its coverage.
- Leave the limit of 12 units and the farm's one-second policy reread as they are.
- Say in the change description what `internal/gatecli` took before and after, from the gate's own test times.
  The report estimates 7 to 9 s; that is no target to meet.

## Fix a race in `TestUntilStop_EnvelopeCurrency`

The row `an envelope the run has moved past is retired and a fresh loop spawned` in `internal/shedverbs` failed in one of 28 gates on Septim:
it found a pid file that should have been gone.
From the code, the loop writes its result first and removes its pid file after that, while the test checks for the file as soon as it has the result.
Confirm that, then let the test wait until the loop has ended before it looks for the pid file, with no fixed sleep.
If the loop itself is wrong, fix the loop.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-25): One repeat of the after call for gatecli

Decision: The after call, lym gate test --gate finalize --host farm --no-carry ./internal/gatecli, runs once more and at once. It waits for no quiet machine and no other run is held. The change description gives the before figure, both after figures and what shared the farm during each, and claims a saving only if the repeat ran alone and is faster.

Rationale: The after figure came while a whole finalize gate ran on Septim, and the before figure came alone, so the two do not compare.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - race-fix-missing-root-cause-trailer (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
