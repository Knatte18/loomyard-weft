---
round: 1
focus:
  - "Scope against the decision record: the diff only moves the no-pair tests onto the pair-a hub template. Do the tests in internal/hubreconcile still build or copy a hub, pair, repository or worktree per test or subtest where the record asks for ordered flows that build each once (e.g. the subtests of TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto and TestEnsure_UnpushedHubWideCommit, and tests that could share one fixture by resetting state)? If folding was judged to shed little, is that said where the record requires it?"
  - "The change description and the record's Measure section: are processes, git calls and top-level test counts stated before and after, from the gate's cost figures on one host? Does the net figure drop, given that each formerly no-pair test now also walks pair-a while the saving is one template build?"
  - "Tests still check what they say: for each test moved from newPrimeOnlyHub to newStaleHub (ensure_integration_test.go), does the added pair leave every assertion as strong as before? Check commit counts, stamp state, failure injection points, notices or mail, and log output, and whether an assertion can now be satisfied or masked by the pair's walk."
  - "Comment accuracy: does the new staleHub doc claim that a pair holding the template's config moves nothing hold for the fixtures that alter or drop board or prime config? Do any test doc comments or names still describe a prime-only or no-pair hub? Is the claim that the test binary builds one hub template true?"
---

Seeded from the decision record and the single commit in range (255ad03ae). No verdict is implied by any entry.
