---
round: 1
focus:
  - "Stencil wording in contracts/stencils/burler/burler-step-fix.md: does the red-check rule require the restore and diff check to finish, with results read, before a later-message commit, and name a never-pushed restore method?"
  - "Same red-check gap in other stencils that ask for a hand-made break (hardener-recipe.yaml and any other): does each follow the same order, or is one left out?"
  - "Rule consistency on _lym: the fixer rule now allows read-only git history commands against _lym; check it for contradiction with other stencils or the shell guard that still say never to run git against _lym, and that write commands stay forbidden."
  - "Throwaway repository location: do burler-fix-self-check.md, both engine edit-directive.md files and burler-cluster-fan.md agree on one literal .scratch path, removal by rm -r, and who removes leftovers; does anything still say rm -rf or leave 'outside the target' ambiguous?"
  - "Merge-base findings: in burler-review-format.md and burler-step-fix.md, do reviewers get a rule not to ask for a figure from another commit's build, and does the fixer get a way to defer such a finding that does not leave it unanswered?"
  - "Parent-made checkout kept until code review ends: do orch-role.md and webster-body-implementer.md say so consistently, and do they contradict an existing release rule elsewhere?"
  - "Reviewer rule on state writers in burler-review-format.md: does it require reading every writer of a state before a finding narrows when code acts on it, and that proposed test rows build only writer-produced states?"
  - "Scope: every changed file maps to an entry in the board entry; check internal/burlerengine/doc.go for a change the entry does not license, and for a doc comment that still matches the stencil text."
  - "Commit messages and test economy: the record's No test seam decision means no test is expected; flag any added assertion on stencil prose, and check the commit messages for claims the diff does not bear out."
---

Seed focus for round 1, set from the decision record and the diff stat of the review range.
