```yaml
lens: code-tests
outcome: reported
```

Task: list the test that pins each behaviour the diff adds or changes, and flag any behaviour no test row pins.

**Per behaviour, the test that pins it:**
- A MEDIUM carried finding deferred in both rounds escalates with cause `stalemate`, and the brief names the finding, its summary and the reason. Pinned by `TestBouncer_CarriedFindingDeferredAgain/MediumCarriedFindingDeferredInBothRoundsEscalates` (`bouncer_stalemate_test.go:330`). On the base the outcome is Stuck.
- The finding must also have been deferred in the round before. Pinned by `FindingFixedInTheRoundBeforeDoesNotEscalate` (round-1 report is `stalemateFixerReport`, which marks F1 fixed).
- The finding must carry an earlier finding (`Carries != ""`). Pinned by `NewFindingDeferredBesideAnEarlierDeferralDoesNotEscalate`.
- A LOW finding never escalates. Pinned by `LowCarriedFindingDeferredInBothRoundsDoesNotEscalate`.
- The check runs only outside the soft-cap window (`!windowOpen`). Pinned by `InTheSoftCapWindowTheSoftCapRuleSettlesTheRound`: without the guard the round would escalate (Awaiting) instead of reaching `Done`.
- BLOCKING counts as gating (`entry.finding.Severity == burlerengine.SeverityBlocking` in `bouncerstalemate.go`, `redeferredCarriedDetail`): **none**. Every escalating row uses MEDIUM, so dropping BLOCKING from the condition fails no row.
- When the review of either round does not read or parse, `redeferredCarriedDetail` returns "" and the round settles as before: **none**. No row lays out an unreadable or missing review for round 1 or round 2.
- The check is skipped when the round already has an escalation record, or the record does not read (`!escalated && readErr == nil` in `bouncer.go`, `settleUndecided`): **none** for the new branch. A replay of a `stalemate` record goes through `stalemated` first, which the existing `TestBouncer_Stalemate` rows pin. No row covers a round whose record holds another cause, or an unreadable record, on the new path.
- `round < 2` returns "": no row. This is trivial, since round 1 has nothing to carry (the round check refuses `carries` there).
- The refactor of `deferredBlockingFindings` onto `deferredReviewFindings` (BLOCKING filter, reasons, mod-time and spawned rules unchanged). Pinned by the existing `escalationfacts_test.go` rows asserting `Deferred` (`escalationfacts_test.go:95,121,145`).
- No existing assertion in the diff is widened or removed. The diff only appends to `bouncer_stalemate_test.go`.

**Findings:**

1. LOW · design · `internal/shedadapters/bouncerstalemate.go` (`redeferredCarriedDetail`): the BLOCKING half of the gating condition has no test row.
   - Every escalating row in `TestBouncer_CarriedFindingDeferredAgain` uses `secondSeverity: "MEDIUM"` (`bouncer_stalemate_test.go:330`).
   - Fix: add a row with `secondSeverity: "BLOCKING"`, `carries: "F1"` that wants `shedengine.Awaiting`.
   - Evidence: the diff piece of `bouncerstalemate.go`, the `gating :=` line; the rows table, test lines 330–336.

2. LOW · design · `internal/shedadapters/bouncerstalemate.go` (`redeferredCarriedDetail`): the failure path has no test row.
   - The doc comment promises that when "a review of either round does not read", the round settles as it would without this check. No row breaks either round's review.
   - Fix: add a row whose round-1 review at `roundReviewPath(..., 1)` is unparseable, with the carried MEDIUM finding deferred in round 2, wanting `shedengine.Stuck` and no escalation record.
   - Evidence: the doc lines "It returns \"\" when … a review of either round does not read" and the `if err != nil { return "" }` branches; the harness `layOutStalemateRound` always writes a parseable review (`bouncer_stalemate_test.go:56–61`).

Tool calls:
- One grep in `internal/shedadapters`. It read `layOutStalemateRound`, to see the round-1 review and report fixtures the new rows inherit, and found the tests asserting `DeferredFinding`, to place the refactor's coverage. My context held neither.

No throwaway repositories created.
