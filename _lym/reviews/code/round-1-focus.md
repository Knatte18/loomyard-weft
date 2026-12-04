---
round: 1
focus:
  - "internal/landingshed/verifygate.go and finalize_batch.go: does each bisection probe run the chain's failed tests first, mark the prefix failing on a repeat failure, and run the whole gate only after a passing probe?"
  - "internal/landingshed/verifygate.go: does the same-head rerun drop its whole-verify fallback when the failed tests cannot be named, and does that path still reach the fixer without an extra whole verify under the lock?"
  - "Failure paths of the failed-tests probe: an unnameable failure, a build failure, a probe that errors rather than fails, and a failed-test list from an earlier prefix; is any of them treated as a pass or a repeat failure wrongly?"
  - "internal/landingshed/verifygate_test.go and finalize_gate_test.go: do the changed tests keep every assertion they had at the review base, and do they stay few and broad rather than one per case?"
  - "pattern/PATTERN-landing.md and internal/landingshed/doc.go: does the changed text match the behavior the diff lands, with no tooling names in repository prose?"
  - "Scope: the decision record's entries on the tiers lint are hub settings and leave internal/gateslot/template.yaml unchanged; does the diff stay out of them and out of cmd/lym's //lym:only markers?"
---

Seed focus from the decision record's added entries and the diff stat of `c2790ac9d..HEAD`.
