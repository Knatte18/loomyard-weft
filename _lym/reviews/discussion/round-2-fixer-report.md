---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied the proposed D2 sheddriver text, with two changes. The wake function's table also holds the no-stamp case (drive_test.go:408), a branch of the rule the proposal left out. And on the self-check's fix-claims finding, `sheddriver.lastRestepAt` gains rows of its own: the function takes the last re-step as an input, so its rows cannot reach the ResumeStop exclusion or the newest-record pick (driverules.go:287), which the eleven-minute and second-crash cases pin today."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Applied the proposed figures file, Describe copy, --no-carry and Notes text, with three changes from the self-check. First, \"and commits it\" became \"the run's own record commit carries the file\", because `_lym` is a symlink to a separate repository that a card's commit cannot stage. Second, the Describe clause is now its own sentence, so the before-any-card bound no longer covers it. Third, the --no-carry claim no longer says the call records costs: a package the Go test cache answers stays unmeasured. The unverified fact I checked: the final-summary spec does not list what Describe reads, but Describe reads the decision record, and D7 now names the file there."
---

# Round 2 fixer report: decision record

## Changes

All edits are in `_lym/discussion/decision-record.md`.

- **F1** (fixed differently):
  - D2's `sheddriver` bullet now sends the repair-count cases to `sheddriver.repairCount`.
  - It sends the last re-step's rules to `sheddriver.lastRestepAt`: a next-driver re-step sets no date, and the newest counted record wins.
  - It moves the wake-restart decision into a staged pure function in a new file. The `CompletedWake` read stays on its branch.
  - That function's `tier0` table holds the no-stamp, eleven-minute, five-minute, second-crash and failing-read cases.
- **F2:** D4's `sheddriver` bullet and the D4 criterion now except `Wait` from the nil rows.
- **F3:** D4's `sheddriver` flow now also runs through:
  - a network-failure wait under its wait record;
  - a pause hold;
  - a hand-over with a failed successor spawn.

  It asserts the seam-call order and the hand-over's notice, lock release and spawn order. The D4 criterion names the wait record, pause hold and hand-over order rows.
- **F4:** D4's `loomshed` `tier1` red-first table now holds the prose-only and code-beside-prose merge-base diff cases.
- **F5** (fixed differently):
  - D7 now writes the before rows into the run's record file `_lym/landing/test-cut-figures.md` before any changing card. The run's record commit carries that file.
  - The `Describe` writer copies the rows into the change description.
  - The before and after calls run with `lym gate test --no-carry`. A package the test cache answers stays unmeasured, and the measured-time rule catches it.
  - The Notes bullet names the file.
- **Prior F6's note:** D6's line opening with "and a CPU time" now joins the sentence before it through a semicolon.

No tests were added or changed, so nothing needed a red check.

## Self-check

- fix-consistency: no findings.
- fix-claims, MEDIUM: the wake function's rows cannot reach `lastRestepAt`'s ResumeStop exclusion or its newest-record pick. Fixed: `sheddriver.lastRestepAt` gains those rows in D2.
- fix-claims, LOW: `--no-carry` does not make a package the test cache answers record costs. Fixed: D7 now says such a package stays unmeasured and the measured-time rule catches it.
- fix-proposal, MEDIUM: the Describe clause sat under "before any card that changes the six packages runs". Fixed: the Describe copy is its own sentence.
- fix-proposal, LOW, and fix-way-forward, MEDIUM (merged): "and commits it" asks a card to commit under `_lym`, a symlink to a separate repository. Fixed: the run's own record commit carries the file.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None. The decision notice for "Deletion goes by the redundancy report, one card per package" settles no finding of this review.
