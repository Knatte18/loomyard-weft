---
round: 2
focus:
  - "Unreadable-snapshot stops: in internal/loomshed/aheadscope.go (AheadSnapshotDirs and aheadScope), does every error for an unreadable plan-ahead record, snapshot listing or snapshot plan directory name a way forward that works from that state, and does a test reach each one?"
  - "Gates that validate a plan: does each of them, including the split-plan part gate (checkPartPlan in internal/loomshed/partcheck.go, reached from ValidatePart and NewPartPlanGate), treat a ref a dependency's snapshot plan creates as the decision record asks, while the plan-ahead record is unmerged and after it is marked merged?"
  - "Rename pairs: what happens to a Rename whose Old side names a member a snapshot plan creates (CanonicalizeHandles and renameDeclSource in internal/planglyph/handle.go, run by resolvePass in internal/planglyph/planglyph.go before its ahead exclusion), and do the code, contracts/specs/loom-plan-checks-spec.md and contracts/stencils/loom/loom-fragment-plan-ahead.md agree on it?"
  - "Member glyphs end to end: does a Go snapshot plan's `plan:<unit>#<Member>` Create admit the current plan's `<unit>#<Member>` through ValidatePlan in internal/loomshed/gates.go, and does a tier-1 test drive that before and after the merged mark?"
  - "Mixed alphabets: do spellings agree when a C# snapshot plan is read against a Go current plan, or a Go snapshot plan against a C# current plan, in both the path and the glyph checks?"
---

The last entry covers a pairing that has not been driven.
