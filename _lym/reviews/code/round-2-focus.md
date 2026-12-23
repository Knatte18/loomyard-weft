---
round: 2
focus:
  - "The unrun-tests record after a guard pass: `resolveGuardsGate` in internal/shedrecipe/entries_gatefixer.go builds NewVerifyGate (internal/loomshed/verifygate.go) with `recordsUnrun` false. The goal says a test a later verify call ran is not on the list Describe reads. Does that hold after a guard pass runs a listed test, without dropping tests that are still unrun or a same-named test of another package, and do the comments and internal/verifytree/doc.go state the behaviour the code has?"
  - "The unrun-tests record after Weaver's passing verify: `passedVerify` in internal/weaverengine/verify.go records from the pass's log, while the `weave` key has scope `all` or `diff`, whose log names no unrun tests. Can a changed test that no call has run still drop off the list, and do internal/weaverengine/doc.go and the tests in internal/weaverengine/run_test.go match what the code does, including an assertion that would fail if the log were never read?"
  - "The Describe reviewer's stencil, contracts/stencils/landing/landing-template-describe-review.md: can the reviewer tell that a listed unrun test is missing from a description, accept a correct not-run line as sourced, and report a figure whose command did not reach the changed code?"
  - "Test coverage of `describeTable` in internal/loomcli/describewiring.go: would any test fail if it stopped reading the unrun-tests record or stopped passing it into `DescribeInputs`?"
  - "PATTERN-research-preamble: the diff carries out proposal 2 of docs/research/retro/retro-20261223-153109/report.md. Do that report's preamble and its index entry in docs/research/README.md both say what has been done and what remains open?"
---

The entries follow the areas the round 1 judgement left open.
