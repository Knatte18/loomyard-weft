---
round: 3
focus:
    - "Symbol Rename whose Old side names a member that only a dependency's snapshot plan creates: follow resolvePass in internal/planglyph/planglyph.go through CanonicalizeHandles into renameDeclSource in internal/planglyph/handle.go, with AheadScope in internal/planparser/ahead.go. Does the gate's behaviour match the claim that a ref a snapshot plan creates passes the glyph resolve pass, for a Go member (including one in a unit the dependency creates), for a C# member, and for an Old side that is a snapshot Rename's New side?"
    - "Agreement on the same Rename case between the code, contracts/specs/loom-plan-checks-spec.md (the glyph-not-found entry), contracts/stencils/loom/loom-fragment-plan-ahead.md and the change description _lym/landing/summary.md: does each state what the gate does, including any case it refuses?"
    - "Coverage of that Rename case in internal/loomshed/aheadscope_test.go (TestValidatePlan_AheadMemberGlyph or a neighbour): is the behaviour driven both while the plan-ahead record is unmerged and after it is marked merged?"
---
The one key still open is the Rename Old side; the entries cover its code, its documents and its tests.
