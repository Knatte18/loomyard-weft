# Raddle files fewer, larger parts, and review lenses stop asking for a test row per branch

`raddle-and-lens-cost` · Task · enhancement, stencil, loom, lenses · draft

# Raddle splits a Sketch into too many tasks (`raddle-fewer-larger-parts`)

### Seen (2026-12-01)

Raddle split the Sketch `board-entry-claude-account` into seven darn tasks under one project.
Most of them change the same packages, so they could only run one after another, and each paid a run's fixed cost.
The operator merged them into four by hand before release, and ruled that raddle files far too many tasks to run unattended (operator, 2026-12-01).
Raddle also filed straight away, with no wait for the operator's approval of the split.

### Idea

Tune the raddle stencil to fewer and larger parts, as the board policy asks for tasks:
merge parts that change the same packages, or that must run in series anyway, into one part;
split only where parts can run in parallel on different packages, or where one part would exceed what one run builds.
Weigh each part's fixed run cost against its size in the proposal, and state why each split stands.

# Review lenses stop asking for a test row per branch (`lenses-broad-tests`)

Follow-up of tests-broad-not-every-corner, which rewrote the test patterns and review rubrics to ask for few broad tests, a test of its own only for a case that broke before or guards something critical.

The lens library in internal/lenses/template.yaml still asks per case: the `coverage` lens says "A branch no planned row reaches is a finding", the `code-tests` lens makes every behaviour with no test row a finding, and `test-gaps` and `guard-reach` lean the same way. internal/lenses/config_test.go pins the coverage and code-tests sentences, so the change touches Go and was left out of that text-only task.

Rewrite those lenses to the rubrics new rule and update the pinned sentences in config_test.go.
