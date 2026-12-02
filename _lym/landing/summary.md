# Raddle files fewer, larger parts; lenses ask for fewer tests

Raddle split a decision record into more parts than the work needed, and each part pays the fixed cost of its own run: setup, plan and review.
Its proposals also needed hand edits before the operator approved them.
The review lenses still asked for a test per branch after the test patterns and review rubrics moved to few broad tests.
This change tunes the raddle stencil, proposal spec and parser, and rewrites the lenses.

## What changes

**Fewer, larger parts.**
`raddle-template-agent.md` now tells raddle to merge work that changes the same packages, or that must run in series anyway, into one part.
It splits only where parts run in parallel on different packages, or where one part would pass about 1,500 changed lines or about eight packages.
The old line that a saving in fixed cost is no reason to merge is gone.
Among cuts with the fewest parts, raddle still takes the one that runs the most parts at once.
Each part's `cost_line` now also says why its split stands, and the proposal spec's worked example shows it.
`loom-rubric-raddle-review.md` makes two parts that should merge a `design` finding, replacing the old finding on a part added only to gain concurrency.

**Open risks become dependencies.**
When an open risk names a task that has not landed, and a part could break it or be broken by it, raddle puts that task in the part's `depends_on`.
A risk whose named tasks have all landed is settled.
The proposal lists it in the new optional key `settled_risks`, a list of `{risk, landed}`, and no part carries it.
`internal/raddleparser` implements this:

- `Proposal` gains `SettledRisks`, and `risk-uncarried` skips a bullet it lists.
- The new check `risk-settled-invalid` rejects an entry in four cases:
  - its `risk` is no Open risks bullet of the record, or a part carries it too;
  - its `landed` is empty;
  - its `landed` lists a slug the bullet does not set in backticks;
  - the bullet names, in backticks, a task or project still open in the list of open work the check receives,
    other than the entry the split itself comes from.
- The review rubric adds a finding for an open risk on unlanded work with no dependency, and one for a settled risk whose task the main branch's history does not show landed.

**Light darn parts.**
A darn part takes `light`, and `solid` only when it risks data.
The stencil and rubric drop "changes widely" and "bundles unrelated changes" as reasons for `solid`: size, packages touched and lines changed are none.
The design was reviewed before the parts are filed, so one code-review round per part is enough.
A part that bundles unrelated changes on different packages is split instead of raised to `solid`.
The stencil asks raddle to name each `solid` part and the data it risks in the text around the table.

**Lenses ask for few broad tests.**
In `internal/lenses/template.yaml`:

- `coverage` lists every decision and acceptance criterion, and one broad test may reach many of them.
  A branch, exit or refusal needs a test of its own only when it broke before or guards something critical, and a miss there is a finding, never BLOCKING.
  A missing test for any other branch is no finding.
- `code-tests` applies the same bound to the diff's behaviours, and makes narrow tests that one broad test could hold a finding that names the broad test.
- `test-gaps`, in the template and in the `go`, `python` and `csharp` sets, leads with critical behaviour and narrow tests one broad test could hold, and says a missing test for any other single case is no finding.
- `guard-reach` no longer asks for a test row per guard.

`internal/lenses/config_test.go` pins the new `coverage` and `code-tests` sentences.

## Design decisions

- A settled risk is exempt from `risk-uncarried` only while no task or project it names is open in the list of open work.
  A task gone from the list of open work passes as landed, since only the main branch's history still shows it.
  The parser cannot read that history, so the review rubric carries the check.
- The `coverage` and `code-tests` lens text says a finding about a missing test for a critical branch is never BLOCKING.

## Check by hand

- Run raddle on a decision record with an open risk on a landed task and one on an unlanded task, and read the proposal.
  The first should land in `settled_risks`, and the second should put its task in a part's `depends_on`.
- The lens text changed with no model run behind it: read `coverage` and `code-tests` in `template.yaml` for any case they now exempt that should still be a finding.

## Merge danger

**Door:** two-way
**Blast radius:** lenses
