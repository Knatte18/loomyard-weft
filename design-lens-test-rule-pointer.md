# Point the review lenses at the shipped test-economy rule instead of restating it

`lens-test-rule-pointer` · Task · enhancement, lenses · draft

Depends on: [`test-rule-one-place`](design-test-rule-one-place.md)

Task `test-rule-one-place` moves the few-broad-tests rule into the shipped stencil `loom-fragment-test-economy`,
which every writer brief includes and every review rubric points at by path.
Build this once that task has landed.

The lens texts still restate parts of the rule: the `code-tests` lens and the plan lenses each say the repository keeps few broad tests,
never one test per case, and when a narrow test is a finding.
They stand in `internal/lenses/template.yaml`, with a tests lens per language under `internal/lenses/sets/`.
`internal/lenses/template.yaml` is hub config, so a wording change there ships through the config layers rather than as a stencil edit.

Make each lens that judges tests name the fragment's deployed path and keep only its own focus.
