---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "No tented agent of lyt could be re-read from this session, so the step names its evidence kinds and says the claims rest on mail 8342 and were not re-read, the fallback the finding allows."
  - id: F10
    disposition: fixed
---

## Changes

Commits `530f400a0` and `b795f908b` change `docs/research/area-trial-lyt.md` and `docs/research/README.md`.
`_lym/landing/summary.md` was edited and passes `lym loom validate-description`; it is not committed.
The guard gate (`lym gate test --guards`) passed after each commit's changes.

- F1: first run rewritten as not tented; steps 1 and 3 and the Step 6 source corrected; the summary corrected the same way.
- F2: step 3 is red; the refusal of mail 276 is quoted; the reused gate calls, the farm landing and the stop rule are stated; the README outcome and summary title match.
  The first item of the last section is the refusal.
- F3: two faults added to the last section; the failed starts are named in step 2.
- F4: step 4 rewritten with the mail times; the idle cause is stated as not established and worded as a fault.
- F6: step 6 names mails 272, 276, 277 and 282.
- F7: Setup lists all six tasks.
- F8: step 8 is green and states the mail to `ten:orch`.
- F9: step 2 lists each claim and where it rests.
- F10: the two slips are in Setup.
- The step 3 intro leaves open when the sixth task was filed, since the records read here do not show it.

No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness, LOW, step 2 against step 1 on `glyph-demo-greet`: fixed, the 14:31:54 start is dated after tenting was set true again.
- fix-code-correctness, LOW, figures copied from the review: fixed, step 3 states the times come from the hub's events, journal and traces.
- fix-code-correctness, LOW, 8 of 8 on `neve`: no change; the figure is from the original report and nothing contradicts it.
- fix-proposal, MEDIUM, step 2 green: fixed differently, the stated reason now names the tented runs that did start and the near-red weight.
- fix-proposal, MEDIUM, step 8 green: fixed, the step says green means the list was made, and the README says the same.
- fix-proposal, LOW, review-sourced times: fixed, same sentence as above.
- fix-proposal, LOW, 14:17:24 against 14:17:11: fixed, both times are named with their sources.
- fix-proposal, LOW, summary says never read: fixed, it says the journal records no read.
- fix-code-consistency, LOW, summary wording of the runs: fixed.
- fix-code-consistency, LOW, sixth task already filed: fixed, the claim is dropped and left open.
- fix-code-consistency, LOW, step 4 sequence: fixed, "then ran" removed.

## Disputed

None.

## Deferred

None.

## Rulings

None. F5 is a `decision`-class finding held by the parent and is left out.
