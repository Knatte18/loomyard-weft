---
round: 2
focus:
  - "contracts/stencils/gatefix/gatefix-body-card.md, the instruction on how the card fixer re-runs a failure: for a failed subtest, a table-driven case included, does the prescribed -run form execute that test? go test splits a -run pattern at a slash only outside parentheses, and the gate exempts a call carrying -run from its empty-run check (internal/gatecli/tierrun.go, emptyTierFailure), so can a re-run that matched nothing be read as a pass?"
  - "contracts/stencils/gatefix/gatefix-body-card.md, same instruction: for each failure kind the report can print (build, vet per tier, a package failure outside any test such as TestMain, panic or timeout, lint comments, lint pattern), does the fixer have a command it is allowed to run that re-checks that failure? Compare with what internal/gatecli/failurereport.go prints and with the tier commands in internal/gateslot/template.yaml, and settle whether each named command compiles or runs what the text says it does."
  - "contracts/stencils/gatefix/gatefix-body-card.md, same instruction: does the re-run form work for a failed test in a nested module, which the report names by import path and which the card call ran in that module's own directory (internal/gatecli/scope.go, internal/gatecli/tiers.go)?"
  - "internal/gatecli/cli.go test command long help and the scope.guardStep field comment in internal/gatecli/scope.go: do both agree with the code, where a --card scope under the card gate key plans no guard step, and does the help stay within any length limit a test holds it to?"
  - "internal/gatecli/scopes_integration_test.go, TestGateTest_Scopes: is it pinned that a --gate card call still runs the vet step over the cards' own packages, and that --guards still forces a guard step under that key?"
  - "_lym/landing/summary.md, the Merge danger section: does it name that the card scope setting under gate.gates.card (internal/gateslot/template.yaml) now means the cards' packages alone with no guard step, does the door call hold against that, and does the blast radius cover everything the diff can break, the implementer and card-fixer prompts included?"
---

The questions cover the card-fixer instruction first, then the gatecli wording, tests and change description.
