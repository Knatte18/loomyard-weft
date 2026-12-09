# Mechanical raddle proposal checks; board merge keeps every decision

The `raddle-stencil-tune` study found 25 split faults that a mechanical check over the proposal would have stopped.
This change adds those checks to `internal/raddleparser.Check`.
They run wherever the proposal is checked: the Raddle-Write gate, `raddle-propose`, `raddle-approve` and Raddle-File.
Each refusal names the fault and the way forward, and it sends the proposal back to the writer.
It also makes `lym board merge` refuse a merge of filed parts that would lose a decision.

## What is refused

- `depends-missing`: a part changes a package that other work changes too,
  and no `depends_on` path orders the part after that work's entry.
  The other work is every run in flight, with the directory of each path it changed since its merge base,
  and every open entry that another split filed, with the packages its part lists in that split's approved proposal.
  `internal/loomcli`'s `raddleBoardContext` reads these into the new `BoardContext.Claims`,
  using the same peer read as `lym loom peers` and the proposals stored in the raddle store.
- `depends-landed`: a `depends_on` on a task or project that the board holds as done.
- `cost-line-sum`: a part's `cost_line` states line counts, such as `1,500 changed lines`, and none of them is the sum of its package sizes.
  A count of deleted lines is not a stated count.
- `darn-too-large`: a `darn` part whose package sizes sum to more than 2,000 changed lines.
- `criterion-cut` and `risk-cut`: a record bullet whose list item goes on past the text the parser reads,
  such as in a second paragraph or an indented fenced block, so that no part can carry it whole.
  The new `discussionparser.CutBullets` names these bullets;
  `SectionBullets` keeps its behaviour and now shares one reader with it.
- A board merge (`Board.MergeTasks`) that removes a part filed from a Sketch is refused
  when a decision id in that part's record would survive in no record:
  neither the kept entry's nor that of another part filed from the same Sketch.
  The refusal names the lost ids, and its way forward is to store a record that holds them on the kept entry with `upsert --record-file`.

## Design decisions

- A proposal part gets a new optional key, `edges_left_out: [{slug, why}]`.
  The stencil allows an edge to be left out when the overlap is a few lines that merge by hand,
  or when the other task removes what the part builds on.
  A mechanical check with no way to record that exception would refuse those proposals.
  An entry with a non-empty `why` excuses the edge, and the operator reads it as part of the proposal.
  The stencil now asks the writer to list the exception there instead of telling the operator in prose.
- `depends-landed` is not judged at Raddle-File, since an entry can land between approval and filing.
  The re-check already treats that entry as landed.
- A released task that no split filed lists no packages, so it makes no claim.
  Its overlap stays with the stencil's rule and the writer's reading.
- Claims compare package paths exactly, as `packages-shared` already does.
  The changed files of a run in flight are mapped to their directories.
- The stencil's darn cut changes from "about 2,000" to "2,000" changed lines, so the text matches the check.
- No new code was needed for the slug check: `slug-invalid` already applies the board's slug rules and the pair slug rule before filing.
- An earlier parser fix already covers the unindented continuation line, the shape of the two splits the study cites.
  The new cut check covers the cases the parser still reads short.
- The second review seat described in the same study is not part of this change.
  The study's preamble and index entry now name the checks it led to.

## Merge danger

**Door:** one-way
**Blast radius:** raddle

A proposal stored with `edges_left_out` is refused by an older binary's parser, which rejects unknown keys.
Reverting the change does not remove the key from proposals already stored.
