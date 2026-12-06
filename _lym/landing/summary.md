# Mechanical checks on a raddle proposal before Raddle-File

A study of 55 raddle splits (`docs/research/raddle/raddle-stencil-tune.md`) found 25 faults that a mechanical check over the proposal would stop.
This change adds those checks to `raddleparser.Check`, so `raddle-propose` and `raddle-approve` refuse the proposal back to the writer with the fault named.
Raddle-File runs most of them too.

## What changes

New findings, each documented in `contracts/specs/raddle-proposal-spec.md`:

- `depends-missing`: a part lists a package that an open task also changes, and no `depends_on` path reaches that task.
  The path may run through the `depends_on` of a task on the board.
  A part whose `cost_line` names the task's slug passes, since the line then says why no edge is kept.
  A task changes the files its run in flight has changed since it forked,
  and the packages its part lists in the approved proposal of another split in the raddle store, a draft's included.
  A file changes a package only when it lies directly in the package's directory.
- `depends-landed`: a `depends_on` names a task or project that is done.
- `cost-line-sum`: a part's `cost_line` states no `<N> changed lines` equal to the sum of its package sizes.
  `N` may carry thousands commas.
- `criterion-cut`, `risk-cut`: a carried criterion or risk is only the start of a record bullet.
  It is reported instead of `criterion-unknown` or `risk-unknown`.
- `darn-over-size`: a `darn` part whose package sizes sum past 2,000 changed lines.
- The existing `slug-invalid` check, which refuses a slug the board would refuse, is unchanged and already ran before filing.

`Board.MergeTasks` now refuses a merge that removes an open entry filed from a raddle proposal and leaves one of its decision ids in no kept record.
The refusal names the lost ids and the `lym board upsert --record-file` way forward.
A record counts when it is the kept entry's own, or belongs to another entry of the same proposal that the merge leaves on the board.

Supporting changes:

- `discussionparser.SectionBullets` now reads an indented paragraph after a blank line as part of its bullet, as markdown reads a list item.
  A bullet with a later paragraph is therefore carried whole.
  `renderBullets` writes such bullets back with their blank lines.
- `raddleparser.BoardEntry` gains `Paths` and `DependsOn`.
  `loomcli` fills them from each open task's run in flight and from stored proposals, and `loomshed` fills `DependsOn` when it files.
- The raddle stencil tells the writer to state `<N> changed lines`, to carry a bullet whole, to give no edge to a done task, and to name the slug in `cost_line` when it leaves an edge out.

## Design decisions

- A filing run skips `depends-landed`, `depends-missing` and `cost-line-sum`.
  They weigh the board and the cost line as `raddle-approve` saw them, and a proposal approved with another cost-line form must still file.
  `darn-over-size`, the slug check and the others still run at filing.
- `depends-missing` is exempt by naming the task in `cost_line`, not by a separate field.
  This keeps the stencil's rule that an edge may be left out when the overlap merges by hand or the other task removes what the part builds on.
- A run in flight whose changed paths cannot be read, such as one on another machine, adds no paths and is logged.
  A stored proposal that cannot be read or parsed is likewise logged and adds none, since an older build may have written keys the parser no longer knows.
- The darn cut is 2,000 changed lines, where the stencil said "about 2,000".
  A part with no seam past the cut is an `arras` part.
- The second review seat that the report describes is not part of this change.

## Check by hand

- A `depends-missing` run against a real board: the path match counts only files directly in a package directory, so a change in a nested directory of a package does not match.
- The merge refusal: it reads decision ids through `discussionparser`, and when a removed sibling's record is absent from the board the entry holds no ids.
  Run a merge of two filed parts of one Sketch to see the refusal and its way forward.
- The stencil in `contracts/stencils/raddle/raddle-template-agent.md` still tells the writer to name a left-out edge to the operator; check that it reads that way beside the new `cost_line` rule.
- The `cost_line` exemption of `depends-missing` and the log of an unreadable run in `loomcli/raddlecontext.go`: check that a run with no readable paths is logged and weighs as having none.

## Merge danger

**Door:** two-way
**Blast radius:** board
