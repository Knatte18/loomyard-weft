---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The review asked to move the two analysis sections and both data tables above the lists; I moved the rewrite list and the cut list to the end instead, which gives the same final order with less text moved. The cut list is lifted out of the fixed-cost section as its own section."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

All in `docs/research/speed/test-time-remeasure-2026-12-06/report.md` and `_lym/landing/summary.md`; no code, so no test to red-check.

- F1: the loomcli clause now gives its alone and beside times and loads, and says slots held do not order the times.
- F2: `## Packages worth a fabricengine-style rewrite` and `## What in the gate's fixed cost could be cut` are now the last two sections.
  The gatecli bullet's "see the section below" became a link to the folding section.
- F3: 245 became 246 in the report and the change description.
- F4: 12.0 s became 11.8 s in the report and the change description.
- F5: tier2 medians are now 1.98 and 0.75.
- F6: a paragraph in `### Which costs more` names the tier1 and tier2 mix and backs the conclusion with tier1-only figures.
  The self-check's one finding corrected its range to the single test it belongs to.

Commits: `0919040c9` (F1 to F6, one group, since all change `report.md`) and `6e6fe1c53` (the self-check's correction).
`lym loom validate-description` and `lym loom lint-comments` pass.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, "3.3 to 78.4 s" credited to all six farm tests when it is one test's range; fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
