# Leaner raddle splits and review lenses that ask for broad tests

Raddle split Sketches into more parts than the work needed: parts that changed the same packages could only run one after another, and each paid a run's fixed cost.
It also left an open risk on an unlanded task without a `depends_on` edge, could not drop a risk whose tasks had already landed, and raised darn parts to `solid` for their size alone.
Separately, the review lens library still asked for a test row per branch after the review rubrics moved to few broad tests.

## Raddle stencil and Raddle-Review rubric

- **Fewer, larger parts.**
  The stencil merges into one part the work that changes the same packages or must run in series anyway.
  It splits only where parts run in parallel on different packages, or where one part would pass the existing darn bound of about 1,500 changed lines or about eight packages.
  Each part's `cost_line` weighs its fixed run cost against its size and says why its split stands.
  The old rules that a fixed-cost saving is no reason to merge, and that no part is added for concurrency, are gone;
  of the cuts with the fewest parts, the one that runs the most parts at once still wins.
- **Risk dependencies.**
  An open risk naming a task that has not landed, which a part could break or be broken by, puts that task in the part's `depends_on`.
  A risk whose named tasks have all landed is listed under the proposal's new `settled_risks` key and carried by no part.
- **Light darn parts.**
  A darn part takes `light`, and `solid` only when it risks data; its size, packages or changed lines are no reason for `solid`, since the Sketch's Discussion already reviewed its design.
  A part bundling unrelated changes on different packages is split instead of raised.

The Raddle-Review rubric judges the same three rules, and its `design` class names them.

## Settled risks in the proposal (`internal/raddleparser`)

- `Proposal.SettledRisks`, JSON `settled_risks`, is an optional list of `{risk, landed}`: the record's Open risks bullet and the slugs of the tasks it names.
- `risk-uncarried` passes a bullet `settled_risks` lists.
- The new check `risk-settled-invalid` refuses an entry whose risk is no record bullet or is still carried by a part, whose `landed` is empty or lists a slug the bullet does not set in backticks, or whose bullet sets in backticks a task or project still open on the board.
- `contracts/specs/raddle-proposal-spec.md` documents the key and the check.

## Review lenses (`internal/lenses`)

`coverage`, `code-tests`, `test-gaps` and `guard-reach` follow the rubrics' rule:
a case needs a test of its own only when it broke before or guards something critical, a missing test for any other case is no finding, and narrow tests one broad test could hold are.
The Go, Python and C# layers' `test-gaps` follow suit.
`config_test.go` pins the new `coverage` and `code-tests` sentences in place of the old per-branch ones.

## Design decisions

- Whether a part "could break" a risk's task is a judgement, so the risk dependency rule lives in the stencil and the rubric rather than in a parser check that would force an edge for every task a risk mentions.
- The parser runs no git, so a task gone from the board passes as landed, as a gone `board_checked` entry already does; the rubric has the reviewer confirm such a task on the main branch.
- A task counts as named by a risk only when the bullet sets its slug in backticks, which keeps a slug that is a prefix of another from matching.

## Tests

`TestCheck` gains rows for a settled risk that passes, one whose task is gone from the board, and one per refusal of `risk-settled-invalid`.
The fixture record's second risk now names the landed task `done-task`.

## Merge danger

**Door:** two-way
**Blast radius:** raddle
