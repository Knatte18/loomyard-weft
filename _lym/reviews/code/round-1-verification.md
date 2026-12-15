---
round: 1
entries:
  - key: codeperchgate-test-only
    status: closed
    finding: F1
    reason: "Commit bf60a4542 deletes CodePerchGate from recipekeys.go, doc.go and samplerrecipe_test.go; no reference remains, the package builds and vets, and the sampler.code_review gate is still pinned by TestSamplerRecipe and RowEntryGate keeps its caller at firstsession.go:100."
---
