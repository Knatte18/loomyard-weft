---
round: 2
focus:
  - "internal/planglyph/handle_test.go, TestCanonicalizeHandles_RenameOldAheadCreated: does any subtest still hand-write a planparser.AheadScope or other planparser output, rather than deriving it by calling planparser.AheadCreates on a parsed dependency plan?"
  - "internal/planglyph/handle_test.go, the same test: does a parsed dependency plan whose card holds a plain glyph Create target, or a Rename pair with a handle New side, yield no declaration head, so a depending plan's rename of that member raises rename-old-unresolved with a detail telling the author to rename it once that dependency merges? Does the test fail if the snapshot-head branch of renameOldSymbol or the Creates-detail branch breaks?"
  - "internal/planparser/handle.go, the doc comment of fileUnitRuleApplies: does it describe where renameDeclSource takes the derived declaration's Unit from correctly, given that renameOldSymbol in internal/planglyph/handle.go builds the symbol from planparser.ParseRef(plan, oldRef) when the ahead scope holds a declaration for the Old ref, and from the resolved old side otherwise?"
---

Round 1 left one BLOCKING design finding on the no-head subtest and one NIT on the doc wording.
The questions above cover both, as the fixes leave them.
