---
round: 1
focus:
  - "Unrun-tests list against the tree Describe describes: enumerate every call that can run tests and pass between the first write of the record and the Describe row (the gates built through loomshed.NewVerifyGate with recordsUnrun true and false, weaverengine's plan-level verify, rerun and batch paths, redfirstgate, landingshed/verifygate, parent-merge verifies). For each, settle whether it replaces the record, leaves it, or should not touch it, so that no test a later verify call ran is listed and no still-unrun test is dropped. Include skipped, scoped-empty, darn-form and budget-finding passes."
  - "internal/weaverengine/verify.go passedVerify: check every pass return in verifyOnce and its callers, and whether a pass that the run then drops or overrides leaves the record speaking for the right call. Check that the test in run_test.go covers the pass paths it claims to."
  - "Staleness of the record across generations, rework and resume: can Describe read a list left by an earlier run, an earlier tree or an archived generation, and does the stencil's reading of `none` and of `Leave out a test the diff no longer adds or edits` hold then?"
  - "landing-template-describe.md, `## Changed tests left unrun`: can the writer follow all its instructions together when the listed lines or the run instruction hold terms that landing.describe_forbidden_terms or the final-summary spec refuse? Also check whether the Describe reviewer's template lets the reviewer check the unrun tests are named."
  - "Dropping the review of the description: for each recipe naming loom-rubric-code-review or its brief form (arras, darn, sampler), including paths where Describe is skipped or entry-gated, confirm a Describe row follows. Check that the brief and full forms agree, and that no remaining sentence in the rubric, the burler or bouncer stencils, docs or doc comments still expects the review to judge or edit the description text or to receive unrun_tests."
  - "internal/loomcli/describewiring.go: confirm the move out of wiring.go preserves behaviour, and whether any test would fail if UnrunTests were not passed from the verify directory into DescribeInputs."
  - "Changed tests in describe_test.go, rubric_test.go and the removed FillsTheUnrunTestsNote subtest: does each still check what its name and comment say, and is coverage of the moved behaviour (record read by the consumer) kept?"
---

The answer key is the decision record's Goal alone. Its other sections are empty and there is no plan.
Its central condition is that the list given to Describe holds for the tree Describe describes, so the record's writers come first.
