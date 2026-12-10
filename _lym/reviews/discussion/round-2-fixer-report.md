---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Step (1) timed the twelve serial tests in one tier1 call whose -run alternation selects only them, not twelve -run '^<Test>$' calls. Go runs serial top-level tests one at a time and the call selected no parallel test, so each ran alone, as twelve calls would show, at one twelfth of the gate calls. Every other step was made as proposed."
  - id: F2
    disposition: fixed-differently
    reason: "The fix's unverified fact holds: lym gate status lists the hub's held gate slots with holder and start. D1 reads it at the call's start and end in place of waiting out the longest tier timeout, and keeps the run records for a run that began and ended between the two reads. The rest was made as proposed, except that the traced GIT_TRACE2_EVENT call is exempt from the rules, after a self-check finding."
---

# Round 2 fixer-report — decision record

## Changes

- **F1** (fixed differently, as the frontmatter says), in `_lym/discussion/decision-record.md`:
  - Measured the serial tier1 tests at `ba53a2d4d` with D1's command and a `-run` selecting the twelve,
    2026-12-10 10:35:48Z, load 11.86 on 12 cores, no slot held at start or end, and no other run record in the span
    (log `_bolt/.lym/gate/runs/20261210T103559Z-tier1-3319782.log`).
    The longest was 0.90 s; the sum was 3.68 s on the `--- PASS` lines, or 3.85 s with `TestWiredCommitStatus_FinishedRunEntry`'s longest parallel row (0.17 s).
    Recorded each time in a new Constraints entry.
  - D6: added a 6 s bound on the serial sum, with a parent over parallel rows counted at its longest row.
    D6 also states which tests the serial set holds, and the record's figures at `ba53a2d4d`.
  - D1's rationale: the package's wall time is bounded below by the serial sum plus the longest parallel test.
  - No test reads above 1 s, so none needed its own bound; D6 now says how a task raises one, within the sum.
  - Replaced "the package pays their sum either way" with the rule that serial steps over one hub shape may share a test and hub copy within its bound.
  - Deleted the fourth Open risks bullet; extended the D6 acceptance bullet with the sum and its bound; added D6's sum to the Auto-mode assumptions.
- **F2** (fixed differently, as the frontmatter says), in `_lym/discussion/decision-record.md`:
  - D1: the overlap check reads `lym gate status` at the call's start and end, states that a run record is written only when its run ends (`internal/gatecli/run.go:866`),
    and keeps the records for runs that started and ended between the reads.
  - D1: the overlap and load rules hold for every timed call, the `-run` alone calls included; the traced call is exempt.
  - D11: "with D1's command, overlap rule and load rule".

No test was added or changed, so no red-check applies.

## Self-check

- fix-claims, MEDIUM, the twelve timed tests leave out the thirteenth serial test, which D4 cuts: fixed.
  Constraints and D6 now name the cut test and state the figures without it.
- fix-consistency, LOW, "the twelve" read as all serial tests: fixed, merged with the fix-claims finding.
- fix-consistency, LOW, the serial set holds `TestLoomVerbs_StaleStampReconcilesBeforeACirclingVerbLoads`, which sets no variable and is outside D6's file list: fixed.
  D6 now states that the set is every test that never calls `t.Parallel`, that one included.
- fix-consistency, LOW, D1's "D6's serial bound" is singular: fixed, now "bounds".
- fix-way-forward, LOW, no way forward once the Open risk was deleted, for a serial test above 1 s: fixed.
  D6 now says the task states its figure and raises that test's bound within the 6 s sum, and the acceptance bullet allows that bound.
- fix-way-forward, note outside its lens, a single alternation `-run` against D1's per-test `-run`: covered by F1's fixed-differently reason; the fix-claims and fix-proposal lenses found that each test ran alone.
- fix-proposal, LOW, "fits D1's 12 s" overstates, since pre-`t.Parallel` setup and template builds fall outside the sums: fixed.
  D6 now says those fall outside both bounds, and that D1's measured package figure holds the 12 s.
- fix-proposal, LOW, the load rule caught the traced call: fixed; D1 exempts it.

## Disputed

None.

## Deferred

None.

## Rulings

None.
