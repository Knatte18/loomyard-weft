---
round: 1
focus:
  - "Stencil diff in `contracts/stencils/raddle/raddle-template-agent.md` against the Goal's rule 'change only where at least two splits show the same fault': does each of the six changes cite at least two splits in the report's matching `### ` section and the change description, and does the report's list for it match the description's list?"
  - "Same stencil diff: does any existing rule get dropped, weakened or contradicted? Check the raised darn cut (about 2,000 lines, tests included) against the remaining text that still states a size, an `arras` count or a `cost_line` sum, and the new `lym board raddle <slug>` mention against the verb the repository actually offers."
  - "Report `docs/research/raddle-stencil-tune.md` against the Goal: does it hold a table of every split read with its faults, a classification tied to stencil passages, a sort of every fault by stencil, mechanical check or second seat, and for the second-seat faults what the seat checks and which splits show each?"
  - "Figures in the report and `_lym/landing/summary.md` (55 splits, 188 parts, 157 matched, 116 faults, 43 splits, 75/25/16, 1.29 median ratio, 49% tests, 2,549 vs 2,038 USD, 1.07 vs 0.73): do the report's own tables and per-split rows sum to the totals the summary and findings state? Check the per-class counts, the by-stopper split and the number of splits in the table."
  - "Trial section: the Goal asks for exactly two past records, one Raddle-Write call each, no repeats, compared with the original split and outcome. Does the report show that, and does the summary's claim that the trial 'counts against the change' for the five-darns-to-two-parts move appear in the report too, not only in the summary?"
  - "Claims of improvement: the darn-cut rationale ('1,500 stated lines landed as about 1,935') and the 1.07 vs 0.73 size ratio need before and after figures from the current code or report data; check they are present and traceable."
  - "Names of the tooling in the diff's repository documents (the report, `docs/research/README.md`, the stencil): flag text that names the board entry, the Sketch or the decision record as the tooling's own record rather than the repository's subject; the stencil and research docs may name what the repository holds as its subject."
  - "Merge danger in `_lym/landing/summary.md`: read the `## Merge danger` section and check the door call and the one-word blast radius against the diff, a stencil edit that changes what every later Raddle-Write call produces."
---

The diff is one stencil edit, one new research report and one README line, with no Go code, so correctness review centres on
scope against the Goal's rules and on whether the report's numbers hold together.
No test-economy or loosened-check concerns apply, since no test changed.
