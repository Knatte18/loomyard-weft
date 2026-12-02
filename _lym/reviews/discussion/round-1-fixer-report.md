---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "D4 states the budget-only flag and the classes of site as proposed, but the queue-batch Finalize's chain gate and bisection give up the batch on a budget-only result so each run lands alone, instead of halting: a halt there charges the batch leader for a package another member touched (internal/landingshed/finalize_batch.go:158-166), against D3's rule. Its acceptance row is a new broad test, since no existing test drives the chain gate or bisection, and Weaver's plan-level verify joins the criterion."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "D5 is restricted to an un-narrowed finalize call as proposed, but D6 picks ceilings from Finalize tier-run records of scope form `all` rather than from un-narrowed calls, since the run record carries ScopeForm per tier run (internal/gateslot/runlog.go:75, internal/gatecli/tiers.go:23) and a --tier0-base call's upper tiers run whole. D5's rationale now names an un-narrowed Finalize call, and the watch-skip sentence says a narrowed call skips only in the tiers it narrows."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed verdict, no budget finding for a package whose re-run failed a test, lets an over-budget package land when the failing test passes in the landing flaky rerun (internal/landingshed/verifygate.go:398-416). D3 instead keeps the first measurement's budget finding beside the test failure, so the result is mixed and D4's mixed-result rule carries the finding through a flaky pass. The killed-re-run sentence in D4 is as proposed."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Round 1 fixer-report — decision record

Every finding's premise held against the code.
All changes are in `_lym/discussion/decision-record.md`.

## Changes

- F1 (fixed differently): D4's verdict-class paragraph now states the mechanism.
  The gate prints its own budget line, and `verifytree.Result` gains a budget-only flag read from that line the way `RunnerCrash` and `MemoryPressure` are read.
  Every caller that branches on `Unjudged()` before a rerun, a bisection or a fixer branches on the flag the same way.
  The sites are named by class: whole-verify reruns, the landing flaky rerun, the queue-batch Finalize, the row verify's `Terminal` result, and the card and detach fixers.
  Weaver's plan-level verify joins the halting sites.
  The Bound says a budget-only result is never rerun, bisected or handed to a fixer at any site that reads `verifytree.Result`.
  Not as proposed: on a budget-only result, the queue-batch Finalize gives up the batch so each run lands alone, rather than halting.
  A halt charges the batch leader for another member's package (`internal/landingshed/finalize_batch.go:158-166`).
  The D4 criterion covers `verifytree.Verify`, the landing verify, Webster's verify gate and Weaver's plan-level verify in their existing tests.
  It adds one new queue-batch test, since no existing test drives `gateChainCommit` or `bisectBatch`.
- F2: D4's Bound keeps budget findings out of the mixed-result path.
  A rerun's verdict keeps the first run's budget findings, and a cold fixer gets only the test failures.
  The criterion gains the mixed-result row.
- F3 (fixed differently): D5 reports a droppable exemption only for a `finalize` call narrowed by neither `--diff` nor `--tier0-base`.
  It says a narrowed call skips watch tests in the tiers it narrows, and its Bound and the tier0 criterion row name a narrowed call.
  D5's Rationale says the drop shows in an un-narrowed Finalize call, the cutting run's or a later one.
  Not as proposed: D6 picks ceilings from Finalize tier-run records of scope form `all`, a field the run record holds per tier run.
  "Un-narrowed Finalize records" names no field the record holds.
- F4: D3's touched set no longer equates with the `diff` scope; it adds no dependents and no green-ancestor base.
- F5 (fixed differently): D3 states the verdict of a re-run in which a test fails.
  The call fails on that test, and the package keeps a budget finding from its first measurement, so the result is mixed.
  Not as proposed: the proposal had the package get no budget finding.
  A flaky pass of that test in the landing rerun would then land the over-budget package.
  D4 says a finding whose re-run was killed names one time and the kill.
  The tier0 criterion gains a row for the failing re-run.
- F6: the re-run's measurements sit in a field of their own, never in `Launches`.
- F7: the re-run takes neither the tier's environment rerun nor the farm's local fallback.
  A shortage, crash, memory-pressure stop or no-verdict farm attempt counts as killed.
  D3's Bound says so.
- F8: the re-run takes its tier run's route and slots, and a farm attempt's lease is kept until the re-run ends.
  The `PATTERN-gate-slot` constraint reads as proposed, and D3's opening line no longer says "held slots".
- F9: D2's never-cached sentence is replaced with the `-count=1` pin and the `test_cache` exception.
- F10: D6's Bound covers machines still on the older `lym` and the reconcile they name.
- F11: the tier1 criterion states the exempt fixture's 600 s ceiling and the sleeps well past 1 s.
- F12: the `warnUnknownKeys` pin moved into D6's Rationale, and the duplicate Constraint is gone.

No test was added or changed: the target is a decision record.

## Self-check

- fix-consistency, LOW: Weaver's plan-level verify was missing from the D4 criterion. Fixed.
- fix-consistency, LOW: D3's "inside the same gate call and its held slots" disagreed with the farm route. Fixed: the line now says "inside the same gate call", and the route sentence names the slots.
- fix-consistency, LOW: D5's Rationale still named the cutting run's Finalize. Fixed.
- fix-claims, LOW: D6's "un-narrowed Finalize records" names no field. Fixed differently: D6 now reads records of scope form `all`. `ScopeForm` is set per tier run (`internal/gatecli/tiers.go:164`, `internal/gatecli/tierrun.go:288`).
- fix-claims, LOW: a `--tier0-base` call narrows only tier0. Fixed: D5 says a narrowed call skips watch tests in the tiers it narrows.
- fix-claims, LOW; fix-way-forward, MEDIUM (merged): no existing test drives the queue-batch chain gate or bisection. Fixed: the criterion asks for one new broad test there.
- fix-way-forward, LOW; fix-proposal, LOW (merged): a farm attempt's lease is released when the attempt ends (`internal/gatecli/farmroute.go:107-118`). Fixed: D3 keeps the lease until the re-run ends.
- fix-proposal, MEDIUM: halting the queue batch charges the leader for another member's package. Fixed: the batch is given up, and each run lands alone.
- fix-proposal, MEDIUM: a failing re-run that drops the budget finding lets the package through a flaky pass. Fixed: the first measurement's finding stays, and the result is mixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
