## Goal

````markdown
# Land pushes the landed tip to origin before its deploy (`land-deploy-waits-for-push`)

### Seen (2026-12-02)

`gate-filter-report-fixes` landed 8eae748d0 on the prime's `main`, and its batten Land row ran the deploy at 08:57 UTC.
The deploy refused: "HEAD 8eae748d0 is not on origin/main; push it to main before deploying to production".
The landing pusher (`lym loom pusher --landing`) was running, started about ten minutes before, but had not pushed:
it was waiting out its interval.
The orch ran `lym loom pusher --worktree <prime> --landing --push-now`, origin took the commit at once,
and `lym batten run gate-filter-report-fixes` resumed Land.

### Idea

- Land marks the landing target push-now before its deploy, and waits for origin's `main` to hold the landed tip,
  up to a bound, before it runs the deploy.
- A deploy refused only because the tip is not yet on origin retries after the push, rather than halting the run for the orch.

# Finalize halt names a stale verify log when the landing failure record cannot be rewritten (`finalize-halt-stale-log`)

Imported from [issue #363](https://github.com/Knatte18/loomyard/issues/363).

Import note: the issue names files under `.lym/`, which is deleted with its worktree, so only what the issue quotes of them reached the board: `/.lym/verify/verify-13.log`.

### What happened

Finalize halted `blocked` with:

```
landing stop: the fixer spent every attempt of Finalize and the landing gate still fails; log: <worktree>/.lym/verify/verify-13.log; fixer commits: b2c3cbb373c1..bd35f9e5f4a7; way forward: fix the failure on the task branch, then `lym loom resume`
```

`verify-13.log` was the single-test rerun made before the fixer session. The fixer had since committed a fix for that test.
The gate run that ended the halt was the next one, `verify-14.log`, and it failed for another reason: `gate test` could not load the hub's `gate.yaml` and ran no test.

The trace shows why the log was stale:

```
level=WARN msg="landingshed: could not read the gate's tiers for the landing failure record" gate=finalize tiers=0 cause="config key \"gate.gates.code-burler-fix\": scope \"own\"; want card, diff, all or marked; ..."
level=INFO msg="landingshed: fixer run ended" row=Finalize mode=finalize end=spent spent=2 cap=2
```

In `internal/landingshed`, `recordFailure` (`verifygate.go`) found no failing tier in the log, fell back to reading the gate's tiers from config, and returned without writing when that read failed.
The spent end of the fixer run (`judge` in `fixerrun.go`) then read the landing failure record left by the earlier failed verify and put its log path in the halt reason.

### Why it is abnormal

- The halt reason names a log of a failure already fixed, and omits the log that shows the real cause.
- Its way forward, "fix the failure on the task branch", sends the reader after a test failure when the task branch needed no fix.

### What to do

- Take the halt's log path from the verify result that was just judged, not from the landing failure record on disk.
- When `recordFailure` cannot write a record, remove the earlier one, or write one with no tier, so a stale record is never read as the current failure.
- When the gate call failed before running any test, say so in the halt reason and give a way forward that fits.

Provenance: task `area-creel-identity`, note `loom-halt-2.md`.

````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - lint-only-failure-reads-as-no-test-run (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
