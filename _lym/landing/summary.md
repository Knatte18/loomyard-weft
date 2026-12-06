# Mechanical checks on a raddle proposal and on a merge of its filed parts

The raddle proposal's checks now refuse the faults that `docs/research/raddle/raddle-stencil-tune.md` lists under "Mechanical checks", each with a finding that names the fault and the way forward.
A merge of filed parts that would drop a decision id is refused as well.

## What changes

- `internal/discussionparser`: `SectionBullets` reads an indented paragraph after a blank line as part of its bullet, as markdown reads a list item's later paragraph.
  Before, the bullet stopped at the blank line, so a part carried the cut text and its spliced record lost the rest.
  `SplicePart` writes the paragraph back with its blank line.
- `internal/raddleparser`: new findings, each listed in `contracts/specs/raddle-proposal-spec.md`:
  - `criterion-cut`, `risk-cut`: a carried text that is only the start of a record bullet.
    It is reported in place of `criterion-unknown` or `risk-unknown`.
  - `depends-landed`: a `depends_on` on a task or project that is done.
  - `depends-missing`: a part that lists a package an open task also changes, with no `depends_on` path from the part to that task.
    `BoardEntry.Paths` carries what each task changes.
  - `cost-line-sum`: a part whose `cost_line` states no `<N> changed lines` equal to the sum of its package sizes.
  - `darn-over-size`: a darn part whose package sizes sum past 2,000 changed lines.
- `internal/loomcli`: the raddle board context fills `Paths` for every open task other than the run's own.
  It takes the files the task's run in flight changed since it forked, read the way `lym loom peers` reads them,
  and the packages its part lists in another Sketch's stored proposal, which covers drafts and released tasks.
- `internal/boardengine`: `Board.MergeTasks` refuses a merge that removes an open entry a Sketch filed when a decision id of its record would be held by no record the merge keeps.
  The kept entry's record counts, and so does the record of any other entry the same Sketch filed that stays on the board.
- The raddle stencil and the proposal spec state the new rules.
  The research report's preamble and index entry record the outcome.

## Design decisions

- A slug the board would refuse was already refused before approval by `slug-invalid`, so that check needed no change.
- The whole-bullet fault came from the record parser, not from the check: the exact-match check already compared carried texts with the parsed bullets, and both stopped at the blank line.
  Fixing `SectionBullets` makes that check hold. The `-cut` findings name the fault in place of a bare "unknown bullet".
- `depends-missing` lets a part go without an edge when its `cost_line` names the other task's slug.
  The stencil already allows an edge to be left out when the overlap merges by hand or the other task removes what the part builds on.
  The cost line is where an unattended writer states that call.
- A path matches a package when it is the package's directory or a file directly in it, so a subpackage's files do not match its parent.
- Raddle-File skips `depends-landed` and `depends-missing`.
  Both weigh the board as the approval saw it, and a dependency that lands, or a run that starts, between approval and filing should not refuse an approved proposal.
- The cost line must state its count as `<N> changed lines`, so the check can read it without guessing.
  Before this, cost lines used several forms, such as "7.12 hundred lines" or "570 changed and 530 deleted lines".
- The darn cut is a hard 2,000 changed lines, the figure the stencil already gave.
  A darn part past it is cut at a seam, or becomes an arras part where none holds.
- The merge rule compares decision ids only within one Sketch, since `D1` of one record is unrelated to `D1` of another.
  It weighs only open entries the raddle store lists as filed parts, and leaves a merge of other entries alone.
- A stored proposal that no longer parses, such as one an older build wrote, adds no paths and is logged, so one old file cannot block every raddle check.

## Merge danger

**Door:** two-way
**Blast radius:** raddle
