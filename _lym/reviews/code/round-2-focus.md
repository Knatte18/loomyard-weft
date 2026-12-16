---
round: 2
focus:
  - "internal/loomcli/localpattern.go and localpattern_test.go: the landing's declared-PATTERN-change read is the code a fix would most likely restructure. Settle whether any test in internal/loomcli still replaces heddlecli.ChangeStoreAndRender with a fake, as PATTERN-test-stand-ins forbids, and whether the no-save path for an unchanged committed entry is still driven by some test."
  - "internal/heddleengine/patterntarget.go (ApplyPatternChanges, ImportPatternEntries) and its tests: settle whether an entry held under the slug pattern-<id> that is not aimed at the pattern-file target can still be deleted, overwritten, or make a landing write fail unexplained, and whether each refusal names a way forward."
  - "Every place the target name pattern-file appears in internal/heddlecli and internal/heddleengine: settle whether it is spelled once as a named constant per PATTERN-code-conventions or is still a repeated literal."
  - "internal/pattern/local.go (committedEntriesIn) and TestCommittedEntries: settle whether a wrapped committed bullet, a background path named by the entry's own link, and relative links inside a background are imported faithfully."
---

Round 2 reviews only the fixes to round 1's findings plus anything they newly touched; settled remainder stays out of scope.
