---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: deferred
    reason: "The Goal's move of the package's decisions into I/O-free code with tier0 table rows needs an inventory of which decisions the remaining tier1 tests drive that no tier0 table row covers, and a production refactor across them; the review itself offers the parent accepting the waiver as the other choice. The parent must either record that waiver, or send the run back to a step that builds the move. The summary's bullet now says plainly that the move is not built and that no inventory was made."
---

## Changes

- F1: ran `lym gate test --wait --no-carry --host local --tier 1 ./internal/beamcli -- -count=1 -v` twice on HEAD, one at a time.
  Run 1: go test 9.507 s, wall 17.0 s (log `20261206T145632Z-tier1-2855729`).
  Run 2: go test 6.251 s, wall 10.4 s (log `20261206T145644Z-tier1-2879730`).
  `_lym/landing/summary.md#Measurements` now holds those two `tier1 | final` rows, and the two sentences that excused the old rows are gone.
  The summary restates the 10 s target, whose source is the decision record, from the new figures: both go test times are under it, neither wall is.
- F1, fixed differently in one part: the review's conditional asked to reword "was cut" only if the new runs show no cut against base.
  The runs show a go test cut in run 2 only (0.2 s in run 1) and overlapping wall ranges, so I reworded the `outcome:` in `docs/research/speed/test-time-remeasure-2026-12-06/report.md` and the index line at `docs/research/README.md:453`, kept identical and opening with `open;`, to say the serial phase was cut and the total moved within the host's spread.
  Commits `71a17e078` and `deb75b6dd`.
- F2: no code change; the summary's design bullet now states the tier0 move is not built and drops the "290 tier0 cases" tally.
  `_lym/landing/summary.md` is not committed, as it lies under `_lym`; `lym loom validate-description` passes.
- No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness, no findings.
- fix-consistency, LOW: the Measurements intro's load figure and "in the order taken" did not cover the new rows; fixed by rewording the intro to say the load is not recorded per run.
- fix-proposal, MEDIUM: the "go test time was cut" outcome rested on one run against host noise; fixed as proposed, reworded to the serial-phase cut.
- fix-proposal, LOW: the 10 s target had no source in the summary; fixed by restating it as the package's tier1 target.
- fix-affected-set, no findings.

## Disputed

None.

## Deferred

- F2: see the `reason` above.

## Rulings

None.
