The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/stencil-shared-review-rules/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/contracts/stencils.TestLoomRubrics/loom-rubric-discussion-review:
contracts/stencils/rubric_test.go:87: shedadapters.ReadRubric("/srv/lf/dl56/tmp/lym-1001/rrvqy/TestLoomRubricsloom-rubric-discussion-review1607581767/001", "loom-rubric-discussion-review") = _, shedadapters: read rubric "loom-rubric-discussion-review": stencilstore: stencil "loom-rubric-discussi...

github.com/Knatte18/loomyard/contracts/stencils.TestLoomRubrics/loom-rubric-code-review:
contracts/stencils/rubric_test.go:87: shedadapters.ReadRubric("/srv/lf/dl56/tmp/lym-1001/rrvqy/TestLoomRubricsloom-rubric-code-review3639076392/001", "loom-rubric-code-review") = _, shedadapters: read rubric "loom-rubric-code-review": stencilstore: stencil "loom-rubric-code-review" includes sten...

github.com/Knatte18/loomyard/contracts/stencils.TestStencils_MarkerPositions/discussion_support_log_path:
contracts/stencils/markers_test.go:184: stencil "loom-template-discussion" has no "## What you may write" heading

github.com/Knatte18/loomyard/contracts/stencils.TestStencils_MarkerPositions/discussion_decision_record_path:
contracts/stencils/markers_test.go:184: stencil "loom-template-discussion" has no "## What you may write" heading

github.com/Knatte18/loomyard/contracts/stencils.TestLoomRubrics/loom-rubric-plan-review:
contracts/stencils/rubric_test.go:87: shedadapters.ReadRubric("/srv/lf/dl56/tmp/lym-1001/rrvqy/TestLoomRubricsloom-rubric-plan-review1628009556/001", "loom-rubric-plan-review") = _, shedadapters: read rubric "loom-rubric-plan-review": stencilstore: stencil "loom-rubric-plan-review" includes sten...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
