---
round: 2
focus:
  - "The operator's Goal line says the test-economy rule must stand in one place that every reader links to, never duplicated. Does any shipped text outside contracts/stencils/loom/loom-fragment-test-economy.md still restate it? Look at contracts/specs/refusal-spec.md (Reaching tests), contracts/stencils/burler/burler-fix-check-rubric.md, contracts/stencils/harden/harden-rubric-review.md, internal/lenses/template.yaml and internal/lenses/sets/*.yaml. Where a copy was replaced by a pointer, was each local rule (classes, severity, exemptions) kept, and can the reader of that text resolve the pointer?"
  - "Does the rule reach the Discussion-Write lens review? internal/loomengine/twill.go hands the raw path of contracts/stencils/loom/loom-rubric-discussion-review.md to the writer, which reads it unfilled. Check what the writer and its forks actually receive, through contracts/stencils/loom/loom-template-discussion.md or the rubric text, and whether _lym/landing/summary.md describes that delivery truthfully."
  - "Do the claims about which briefs include the fragment and which rubrics point at it hold? Compare the header of loom-fragment-test-economy.md, the LoomFragmentTestEconomy doc comment in contracts/stencils/stencils.go and pattern/PATTERN-test-speed.md against the briefs that write, plan or fix tests (webster implementer, weaver batch, the verify, landing and gatefix fixers, the sampler agent) and the rubrics that judge tests. Does every added include resolve where that stencil is rendered?"
  - "docs/research/one-instruction-per-job.md proposes this fragment as one of its jobs. Do its yaml preamble and its entry in docs/research/README.md say what has landed and what has not, and agree with each other?"
---

The entries cover the four questions the change still has to settle: copies of the rule, delivery to the Discussion-Write reader, the reach claims and the study record.
