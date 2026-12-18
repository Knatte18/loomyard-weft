# Name the operator-step user note in the two-levels notice

The notice the `beam-autonomy-two-levels` reinterpretation flags for a hub tells the operator what the move to the levels `halts` and `full` changes.
Its line on a step only the operator can take named two effects: the run is held, and the step reaches the operator on Slack.
At both levels the run relay now also files one user note on the board for such a halt, naming the step and the commands that close the note, lift the hold and resume the run.
The line in `internal/dobbyengine/autonomyfold.go` now names that note too, so the notice matches what a hub gets.

## Design decisions

- Only the notice's wording changes.
  The reinterpretation keeps its ID, and its rewrite of the hub's files is untouched,
  so a hub that already applied it is not told again; one that reconciles after this change reads the new line.
- No test pins the notice's wording, and none is added: the line is text a person reads.

## Merge danger

**Door:** one-way
**Blast radius:** reconcile

A hub that reconciles while this is in place shows the new line, and a revert does not unsend that notice.
