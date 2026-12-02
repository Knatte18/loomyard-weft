# Raddle files fewer, larger parts with risk dependencies and light darn parts; review lenses stop asking for a test row per branch

`raddle-and-lens-cost` · Task · enhancement, stencil, loom, lenses, profiles · running · Code-Burler-Review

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

# Raddle turns an open risk on an unlanded task into a dependency (`raddle-risks-to-deps`)

### Seen (2026-12-02)

The operator adjusts every raddle proposal before approving it.
In the proposal for `test-package-time-budget`:

- An open risk named an unlanded task, `fabric-tests-flows`, that a part could fail, yet the part carried no `depends_on` on it; the orch had to ask for the edge.
- Two open risks named tasks that had already landed on main (`finalize-tier2-no-cache`, `gate-filter-report-fixes`).
  Raddle could not drop them: its risk-uncarried check fails on any record risk no part carries, so a settled risk stays until the record is replaced.

### Idea

- When an open risk names a task that is not landed and a part could break it or be broken by it, raddle puts that task in the part's `depends_on` itself.
- Raddle checks each risk's named tasks against the board and main; a risk whose tasks have all landed counts as settled.
  The risk-uncarried check passes a settled risk, and the proposal lists it apart, never as a part's open risk.

# Raddle gives a darn part from a Sketch light, and solid only when it risks data (`raddle-sketch-darn-light`)

### Operator decision (2026-12-02)

A darn part raddle files from a Sketch takes profile `light`, one Code-Review round, and `solid` only when it risks data.
Its size, the packages it touches or the lines it changes are no reason for `solid`: the Sketch's Discussion already reviewed its design.
A darn task made from a plain note keeps its two rounds, since nobody reviewed its design.

### Seen (2026-12-02)

The raddle stencil (`contracts/stencils/raddle/raddle-template-agent.md`) gives a darn part `light`,
and `solid` when it "risks data, changes widely or bundles unrelated changes".
Raddle used "changes widely" to give both parts of `test-package-time-budget` `solid`, one for nine packages and one for about 1,400 lines;
the orch set both back to `light` by hand.
Tokencount since 2026-11-25 puts Code-Review at 41% of all run cost, most of it in darn, where the review checks design as well as code.

### Idea

- The stencil's rule reads: a darn part takes `light`, and `solid` only when it risks data; say so in the text around the table.
- A part that bundles unrelated changes is split instead of raised to `solid`.

# Review lenses stop asking for a test row per branch (`lenses-broad-tests`)

Follow-up of tests-broad-not-every-corner, which rewrote the test patterns and review rubrics to ask for few broad tests, a test of its own only for a case that broke before or guards something critical.

The lens library in internal/lenses/template.yaml still asks per case: the `coverage` lens says "A branch no planned row reaches is a finding", the `code-tests` lens makes every behaviour with no test row a finding, and `test-gaps` and `guard-reach` lean the same way. internal/lenses/config_test.go pins the coverage and code-tests sentences, so the change touches Go and was left out of that text-only task.

Rewrite those lenses to the rubrics new rule and update the pinned sentences in config_test.go.
