---
round: 2
focus:
  - "docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md preamble `outcome` (around lines 9-10) and its `Outcome:` line in docs/research/README.md (around line 473): does each acted-on item now carry a landing commit or slug, as README line 30's field definition and PATTERN-research-preamble require? Are the two texts identical apart from indentation? Does any other part of the line still say rank 4 is fully built when the timeout row keeps its 3 s unit?"
  - "internal/gatecli/test_integration_test.go around lines 1094-1095, the tier timeout row: is the unit long enough for the held stand-in to exec and write its record before the timeout kills it on a loaded machine, so that g.standIn and the process-gone check never race the kill, as PATTERN-test-speed's rule on bounds a loaded machine can reach requires? Do _lym/landing/summary.md's Design decisions and Measurements now agree with the unit the code uses?"
  - "internal/gatecli/detachfront_integration_test.go around line 82, the comment above `const joinMargin`: does it state what the requireLive check after the joining call depends on, namely that a runner the join did not renew would have read the lapsed lease and ended within the margin?"
  - "pattern/PATTERN-test-speed.md around line 163: does the section heading over the //lym:only bullets cover the new gatecli farm-rig bullet, and does any .md or .go file link to the old heading anchor?"
---

The first three entries follow up on fix commits made after round 1's review, which no reviewer has read yet. The last entry checks a heading rename for broken links. Whether the 20 s aim counts as met is left to the run's parent, so no entry asks the reviewer to settle it.
