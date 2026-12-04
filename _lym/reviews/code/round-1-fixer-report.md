---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

- F1, commit `8e70fae54`: `listenerLeaser` in `internal/gatecli/farmroute.go` has a `now func() time.Time` field, and `Farm` reads it instead of `time.Now()`.
  `leaser()` in `farmchoice.go` and the leaser in `farmroute_integration_linux_test.go` set `now: time.Now`.
  `TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial` takes a `readAfter` column in place of `startedAgo`.
  It builds the leaser with a clock fixed at `readAt` and sets the start stamp's mtime from `readAt`.
  The `farmlisten.ReadState` / `record.Started` / `state.WriteJSON` block is gone; the `state` import stays, since another test uses it.
- F2, commit `c4e7e175b`: the `FirstDialGrace` doc in `internal/farmlisten/state.go` names the margin as one candidate's dial timeout.
  It says a pass that first waits out an unreachable candidate may dial later than the grace, after which the call runs here.
  The value is unchanged.
- F3: `_lym/landing/summary.md` reads `**Door:** one-way`.
  The summary's Change section also says "one candidate's dial timeout" in place of "a margin for the handshake", which the self-check found stale after F2.
  `lym loom validate-description` returns ok.
  The file lies under `_lym`, so it carries no commit.

Red-check of `TestListenerLeaserFarm_ACallThatAsksForTheFarmAwaitsAnExpectedDial`, run through `lym gate test --tier 0`:

- `AwaitsFirstDial` forced to return false: `AFreshListenerAwaitsItsFirstDial` failed.
- `AwaitsFirstDial` without its `now.Sub(s.Started) < FirstDialGrace` bound: `ARecentStartOverSSHIsAwaited` and `AStartARetryAgoIsNotAwaited` failed.
- The stamp check in `awaitedDial` forced false: `ARecentStartOverSSHIsAwaited` failed.

Each break was restored by an edit; `git diff` then showed only the intended changes.
The tier-0 run of `./internal/gatecli ./internal/farmlisten` passes, and `lym loom lint-comments` returns ok.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, the summary's Change section still said "a margin for the handshake" after F2; fixed as proposed in the summary.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
