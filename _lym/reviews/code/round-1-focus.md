---
round: 1
focus:
  - "internal/planglyph/handle.go `renameDeclSource` and `renameOldSymbol`: when `plan.Ahead.Creates(oldRef)` holds, is the new declaration derived from the snapshot plan's Create declaration, and does the quarry path stay unchanged when it does not hold?"
  - "internal/planparser/ahead.go `AheadScope`: are the snapshot plans' declarations carried and looked up correctly, including a member created by more than one dependency, a missing declaration, and a nil or empty scope?"
  - "Does a Rename pair whose Old side a dependency's plan creates no longer raise `rename-old-unresolved`, and does a Rename whose Old side resolves nowhere still raise it?"
  - "contracts/specs/loom-plan-checks-spec.md and contracts/stencils/loom/loom-fragment-plan-ahead.md: do the two changes state what the code now does, with no leftover claim that such a rename must wait for the dependency to merge?"
  - "internal/planglyph/handle_test.go and internal/planparser/ahead_test.go: do the new tests catch a break of the derivation, without duplicating an existing test's coverage?"
  - "internal/planglyph/status_enforcement_test.go: does the allowlist change widen what the status-read check permits beyond `renameOldSymbol` and `renameDeclSource`?"
---

Seed focus for round 1, set from the board entry in the decision record's `## Goal`.
