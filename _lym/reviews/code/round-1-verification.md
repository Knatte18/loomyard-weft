---
round: 1
entries:
  - key: landing-test-fakes-heddlecli-store
    status: closed
    finding: F1
    reason: "internal/loomcli/localpattern.go now has the pure declaredLocalPatternChanges, and localPatternApplier passes its result straight to heddlecli.ChangeStoreAndRender; localpattern_test.go tests only that function against literal changes and committed flags, with no changeStore fake or heddleStoreChanger type left."
  - key: pattern-file-target-literal-repeated
    status: closed
    finding: F2
    reason: "heddleengine.PatternFileTarget is exported and used across heddleengine; heddlecli/importpattern.go (errNoCommittedPattern and Long text) and verbs.go concatenate it in place of the literal, and no patternFileTarget remains."
---
