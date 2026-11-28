---
round: 2
focus:
  - "internal/gatecli/only.go (markedScope, withOnlyTests, targetNamesDir) with guardStepRun in internal/gatecli/tierrun.go: for explicit targets beside a --gate key of scope marked, does the caller learn which tests run, which targets were dropped and whether their own -run was replaced, and can any such call exit 0 without saying that the selected test never ran?"
  - "internal/gatecli/scopes_integration_test.go, the marked-key subtest: which accepted and refused target spellings, calls under -C, calls with several targets and listing failures does a row fail on if the behaviour breaks?"
  - "The way forward for running one unmarked test, as written in internal/gatecli/only.go, internal/gatecli/doc.go and contracts/stencils/darn/darn-fragment-make-change-gated.md: do the spellings agree, select only the named test, and hold for every runner the text is rendered for?"
---

The entries cover the narrowed marked call's behaviour, its test coverage and the wording that points callers elsewhere.
