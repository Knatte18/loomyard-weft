---
round: 2
focus:
  - "internal/loomrecipe/recipekeys.go, doc.go and samplerrecipe_test.go: does any function outside a _test.go file remain reachable only from tests after the deleted loomcli codeBudgetZero and CodeReviewOff seam, against PATTERN-test-only-code?"
  - "internal/landingshed/finalize_verify_test.go and verifygate.go (failureRecorder at lines 125 and 166): does a test still assert the failure recorder's trace copy, trace error, empty-HEAD skip and build-record behaviour that Finalize runs, now the parentalign_test.go file is deleted?"
  - "internal/shedrecipe/entries_implementer.go guardPassWhenDone and internal/loomshed/guardpass.go: does the guard-pass notice claim a cold fixer ran only when one could have run?"
  - "contracts/specs/shed-recipe-spec.md, contracts/specs/landing-fixer-report-spec.md, pattern/PATTERN-test-speed.md and docs/overview.md: do they agree with the code and with shedrecipe/doc.go on the guards element, the Parent changes section and the landing halt causes?"
---

Focus targets the sites touched by the round-1 fixes.
