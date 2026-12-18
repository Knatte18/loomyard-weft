---
round: 2
focus:
  - "contracts/stencils/gatefix/gatefix-body-card.md and gatefix-fragment-commit-rules.md: does each commit rule for a gate fixer live in exactly one shipped text that the others include, does the card fixer receive every rule that applies to it (the `fix:` subject, the `_lym` line, the `Pattern-Departure:` trailer), and does no included rule contradict the card's rule to leave edits inside its uncommitted diff uncommitted? Check the stencil registry and contracts/stencils/markers_test.go for any new fragment."
  - "internal/gatecli/detachfixer.go: compare every path that settles a cold fixer (fixAndRerun, and settleLiveFixer when a later call finds a live fixer left by an earlier run). Does each apply the same check for uncommitted edits outside the card's work before a green result can stand, and do the tests in TestRunWithFixer exercise each path?"
  - "internal/gatecli/detachfixer.go, uncommittedOutsideCardWork and its callers: what happens to a path that was dirty before the fixer ran and is clean afterwards (committed into a fix commit, or reverted), and does the change description claim more than the check does?"
  - "_lym/landing/summary.md, the `## Merge danger` section: does the stated blast radius cover everything the diff can break, including the build-skew result in weaverengine and shedadapters, how loomcli classes that halt, and the card fixer stencils?"
---
