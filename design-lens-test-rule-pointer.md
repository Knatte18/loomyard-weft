# Point the review lenses at the shipped test-economy rule instead of restating it

`lens-test-rule-pointer` · Note · enhancement

The shipped stencil `loom-fragment-test-economy` now holds the few-broad-tests rule once, and every writer brief includes it while every review rubric points at its path.
The lens texts in `internal/lenses/template.yaml` still restate parts of it: the `code-tests` lens and the plan lenses each say the repository keeps few broad tests, never one test per case, and when a narrow test is a finding.
That template is hub config, so a wording change there ships through the config layers rather than as a stencil edit.
Idea: each lens that judges tests names the fragment's deployed path and keeps only its own focus.