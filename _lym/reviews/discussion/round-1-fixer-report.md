---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied the proposed D2 staging text and Review: D2 criterion, with two changes from the self-check. The proposal's last sentence, that an unstageable rule keeps its flow test (D4), named a flow D4's Bouncer flows may not hold, and D5 would still delete its narrow test as covered. It now reads that such a rule gets no row and keeps the test that proves it today, which D5 does not delete. A sentence also says each stage counts as a moved function with its own tier0 table test, so the D2 criterion's one table per function covers staged rules."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposal asked for one row per optional Deps group. pattern/PATTERN-shed-driver.md lists a Verify group that internal/sheddriver/drive.go's Deps does not declare, and TestGoDriver_Settle's noCommit row covers the CommitRecords closure, which is not a group. D4's sheddriver bullet and the D4 criterion now ask for one row per optional group or closure on Deps that the driver wires, CommitRecords included. The rest of the proposal is applied as written."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Applied the proposed copy step, Notes extension and fallback with two changes. The proposal's \"before any card runs\" contradicted the Notes, which have a card make the call, so it now reads before any card that changes the six packages runs. The fallback without --slug could pick up this run's own post-change rows, so it is now limited to a row measured before the run's first change to the six packages. Its antecedent is restated because the F8 pin now sits between it and the measured-time rule."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposal credits internal/gatecli/counters.go with leaving a cached package out of the record's costs. counters.go only leaves the package unmeasured (observePackage, observeBudget), and checkCosts in internal/gatecli/ratchet.go:223-233 writes costs only for measured packages. The pin names both files for their parts."
---

# Round 1 fixer-report — decision record

Every change is in `_lym/discussion/decision-record.md`.

## Changes

- F1 (fixed differently): D2 now says that a read made only on some branches, or after an effect, keeps its branch and its order.
  The decision is split into ordered stages, each with its own table test.
  A fact carries its read's error as a value.
  The text names the Bouncer settle-path reads and seam calls.
  A rule that cannot be staged keeps the test that proves it today.
  The Review: D2 criterion checks branch and order on the hard-cap retire path and on an escalation-record replay.
- F2: the D2 criterion asks for a row per branch, plus a row for each deleted case that broke before or guards a record or run state.
  D5 Deleted gains the matching bullet, and the Review: D5 criterion gains the matching reason.
- F3 (fixed differently): only the `TestGoDriver_Settle` cases that `decideDrive` or its fact functions decide become rows.
  D4's `sheddriver` flow becomes a table asserting settle records and hand-back disk state.
  It holds one nil row per wired optional `Deps` group or closure, `CommitRecords` included, and the D4 criterion says the same.
- F4: D4's `loomshed` tier1 now keeps one clean-gate table and a red-first table of only the git-needing hold and held-tree cases.
  The per-label verdict cases go to D2's tier0 rows.
- F5 (fixed differently): D7 copies the before rows into the change description right after the before call, before any card that changes the packages.
  Its fallback reads the newest `tier1` row without `--slug` measured before the first change, with that row's host, and D6 judges against it.
  The Notes bullet says the card that makes the call records the rows.
- F6: D6 states 0 after figures, with a reason, for a package left with no `tier1` test.
- F7: D2's Bound covers duration literals and `MS`/`Ms` constants leaving a file on the daemon-wakeups wait-file list.
  The bound's "so" clause and the Review: D2 criterion now cover literals and constants as well as calls.
- F8 (fixed differently): D7 pins the measured-time rule.
  The pin names `report.go` for `measured`, `counters.go` for a cached package left unmeasured, `ratchet.go` for writing no cost for it, and `run.go` for a carried record holding no costs.
- Self-check follow-ups: the Review: D7 criterion now asks for the fallback row's host and admits D6's 0 after figure.

No test was added or changed; the round's target is a decision record, so nothing was red-checked.

## Self-check

- fix-consistency, MEDIUM, D7 "before any card runs" against the Notes bullet: fixed (merged with the matching fix-way-forward and fix-proposal findings), D7 now says before any card that changes the six packages runs.
- fix-consistency, LOW, Review: D7 criterion stale against D6's 0 figure and the fallback's host: fixed, the criterion names both.
- fix-consistency, LOW, the D2 Bound's "so" clause and the Review: D2 criterion miss the literal bound: fixed, both now cover literals and constants.
- fix-consistency, LOW, staged rule against one table per function: fixed, each stage counts as a moved function with its own table test.
- fix-consistency, LOW, "no such row" lost its antecedent: fixed, the fallback restates "no row measured after that call's start".
- fix-way-forward, MEDIUM, the fallback without `--slug` can read this run's own post-change row: fixed, the fallback is limited to a row measured before the run's first change.
- fix-way-forward, MEDIUM, D7 and the Notes disagree on when the before rows are copied: duplicate of the fix-consistency MEDIUM, fixed there.
- fix-way-forward, LOW, an unstageable rule's named flow may not exist: fixed, such a rule keeps the test that proves it today.
- fix-proposal, MEDIUM, one row per optional `Deps` group names a missing `Verify` group and drops `CommitRecords`: fixed, rows per wired optional group or closure, `CommitRecords` included.
- fix-proposal, LOW, "before any card runs" against the Notes: duplicate of the fix-consistency MEDIUM, fixed there.
- fix-claims: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
