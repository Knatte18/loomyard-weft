---
round: 2
focus:
  - "In internal/loomshed/redfirstrules_test.go and redfirstgate_test.go: does any test hand-write another module's output (PATTERN-test-stand-ins), such as a verifytree.Result, and is the mapping from a crashed check run to an unjudged answer held by a test that would fail if redFirstRunFactsOf stopped carrying the unjudged fact?"
  - "In internal/shedadapters/bouncerdecisionrules_test.go and bouncercaprules_test.go: does every branch of decideDecisionRoute and decideSoftCap have a row that reaches that branch and no earlier one?"
  - "In internal/shedengine/step_test.go (TestStep_ResumeFromHaltedStates and the other state tests): does a test show that a status file in each valid state, StateCancelled included, passes the read gate, and would it fail if that state left State.valid?"
  - "In _lym/landing/test-cut-figures.md and the commits of the range: does every deleted or folded test have a named holder that really drives the deleted behaviour, or a Loosened-Check trailer with a measured cause where no kept test holds its assertions?"
---
