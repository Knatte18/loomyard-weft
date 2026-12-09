---
round: 1
focus:
  - "internal/lenses/template.yaml, `fix-code-consistency` against `fix-affected-set`: does the new text keep every check
    `fix-affected-set` makes for Code-Review (per-finding own-search rerun, one tool call per finding, every member covered,
    most-severe-first when over the cap, the unchecked-findings list), with nothing dropped or weakened?"
  - "Same lens against `fix-consistency`: does it keep the sibling and twin check, and does the added wording
    (callers, tests, docs) widen or change it in a way the record does not license?"
  - "Fan wiring: `fix-code` lists exactly fix-code-correctness, fix-code-consistency and fix-proposal, while `fix-plan`
    and `fix-discussion` still use `fix-consistency` and `fix-affected-set` unchanged. Is any other fan or reference to the
    old fix-code lenses left stale, anywhere outside docs/research?"
  - "internal/lenses/config_test.go: do the new lens count, fan size, fan order and the phrase pins for the new lens
    match template.yaml? Do the phrase assertions on static lens prose fall under the test-economy rule against
    assertions on static prose?"
  - "docs/research/lens-fan-overlap.md and docs/research/README.md: do `status: acted-on` and the `outcome` text match what
    the diff landed, and does the README entry follow the format the other acted-on entries use? Does the commit
    message's claim of one fork in four cut hold against the fan?"
---

Seed focus for round 1. The diff is small: one lens added, one fan changed, one test updated, two research docs edited.
