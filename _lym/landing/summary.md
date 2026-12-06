# Record arbiter rulings in the run's record file, not as board notes

A call on how a run goes on, made after review has begun, no longer becomes a `Decision for <slug>: …` board note.
It is now a ruling, written into a new `## Rulings` section at the end of the run's record file that `internal/discussionparser` parses.
Only follow-up work the run does not do reaches the board, as an ordinary note in the project of the run's own board entry.
Such a note is titled by the work and carries the module labels of what it changes.

Before this change, every review escalation the arbiter settled after that point left a note in P0 with the whole ruling as its title.
The notes were no work, and someone removed each by hand after the run merged.

## What changes

- `internal/discussionparser` gains the `## Rulings` section and its `<!-- lym:ruling … -->` blocks (`rulings.go`).
  Only Go writes them.
  `CheckRulingsKept` makes `replaceFileRefusal` in `internal/loomcli/decision.go` refuse a `decision replace` file that drops or changes a block,
  as `CheckCarryOversKept` does for carry-over blocks.
- `lym loom decision rule <slug> --by parent|operator --call <text>` is new (`internal/loomcli/ruling.go`).
  It writes the call into the record under the run's decision lock and commits the record.
  It refuses a run whose review has not begun, where the call is a decision for `decision add`.
- The arbiter verb records each ruling its resume carries before it prints the resume.
  A ruling's follow-up is filed through the existing note filer, in the project of the run's own board entry, with the ruling's module labels.
  `sheddriver.ArbiterNote` gains `Labels` and `InTaskProject` for this, and its filing-failure text names both.
- `shedarbiter` drops `DecisionNoteTitle` and takes a `RecordRulings` seam in its place.
  The arbiter files no `Decision for <slug>:` note any more.
- The refusals of `decision add` and `decision replace` after review has begun, the `parent-review answer` way forward and the arbiter's escalation brief
  (`answerRoute`) point at `decision rule` for a call on how the run goes on, and at a board note only for work outside the run.
- The pull-request text and the merge commit message carry the rulings:
  `completeSummary` in `internal/landingshed/finalize_pr.go` appends a `## Rulings` section after the regression check,
  filled through `landingshed.Deps.Rulings` by `internal/loomcli`.
  The section is absent when the run received no ruling.
- The code-review rubric (`loom-rubric-code-review.md`) names the `## Rulings` section as the one record section that is not the writer's own claim.
  A finding a ruling settled is not raised again unless the diff changed the code the ruling names.
- Specs, docs and prompts follow: the discussion and final-summary specs, the orch role files, the arbiter, code-review rubric and darn stencils,
  and `docs/overview.md`.

## Design decisions

- A ruling sets no scope and settles no point the record's decisions leave open.
  Agents and reviewers read it as how a review segment closed, which is why it sits beside the decisions and not in them.
- A ruling's ID derives from its author, finding and call, so a repeated identical call rewrites its own block and adds no second.
- The arbiter's ruling writer, `decision rule`, `add`, `replace`, `store` and the carry-over writer share one per-run decision lock.
- The arbiter's `verdict.yaml` is unchanged and still holds the verdict.

## Rulings received

The run received no ruling, so the merge text carries no `## Rulings` section.

## To check by hand

- The Decision-for route for decisions made before the record exists is unchanged:
  `contracts/orchrole/orch-role.md` still sends them to a `Decision for <slug>:` note through `orchengine.DecisionNoteTitle`,
  and `darn-template-write.md` and `loom-template-discussion.md` still read that note.
  The requirement that no such note is filed by anyone can be read as covering this route too;
  the change takes the narrower reading, that it covers calls made after review has begun.
  Confirm that reading, or file the work to give pre-record decisions another route.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
