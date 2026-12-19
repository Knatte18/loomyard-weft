---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Filled the Neve tier 2 row as proposed. The Septim reason is scoped to the report, since run records name each finalize run's tier and hold whole-tree Septim tier 2 times, which the proposed wording hid."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The 2026-12-08 call already tested part of the lymnet code in main-module packages such as farmlisten and farmwire, so the report does not call the whole module new work."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Changes

Commits `fac583bad` and the one after it, over `docs/research/bench-tier-times-neve-septim.md` and the research index.
`_lym/landing/summary.md` is edited and passes `lym loom validate-description`.

- F1: the Neve tier 2 row, its load row and notes; the Answer, `## What the report lacks`, the index entry and the summary.
- F2: the Neve CPU cells, the run records as a source and the CPU bullet.
  The Septim CPU cells now carry one decimal, like Neve's.
- F3 (fixed differently): the `lymnet` weakness bullet and a sentence in Findings item 2.
- F4: the test-count gap under the Figures table, with its cause stated as not established.
  The farm's skips that passed on Neve are counted in Septim's record (`internal/gatecli/farmroute.go`, `runSkippedHere`).
- F5: the four call ids under `## Method` and in the comparison table.

No test was added or changed.
`lym gate test --guards` passed before each commit.

# Self-check

- fix-code-correctness, MEDIUM, the `lymnet` wording overstates the new work: fixed with the fix-code-consistency one.
- fix-code-consistency, MEDIUM, same defect: fixed as proposed.
- fix-code-consistency, LOW, the summary's comparison sentence omits the second `go` command: fixed as proposed.
- fix-code-consistency, LOW, the summary title names only tiers 0 and 1: fixed as proposed.
- fix-proposal, MEDIUM, Septim tier 2 run records exist: fixed as proposed, by scoping the claim to the report;
  no Septim figure was added to the table.

# Disputed

# Deferred

# Handed to the parent

# Rulings
