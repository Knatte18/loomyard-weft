# Keep one board entry per recurring friction, with a count of the runs it stopped

`recurring-friction-one-entry` · Note · feature, board, selfreport, dobby

## Seen

On 2026-12-18 the hub landed 55 tasks on `main`, and a large share were lym fixing friction from its own runs.
Each run reflection becomes a GitHub issue, then a note, then a task.
When the same stop comes back, it reads as a new thing:
nothing on the board says that a stop has happened five times or which runs it stopped.
With triage at `immediate`, triage sees one note at a time, so it rarely bundles.
It makes one more task and chains it behind the others.
An example on that day: six burler tasks in `internal/shedadapters` stood in one chain
(burler-fix-rerun-no-review, burler-fix-no-review-on-resume, burler-fix-no-accepted-review,
burler-fix-gate-no-comment-lint, bouncer-gate-misses-guards, round-check-unpadded-card-names).

## Idea

- One entry per friction.
  When a new reflection or issue names the same stop as an open entry, it is folded into that entry instead of becoming its own.
  lym code decides "the same stop" from the row, the cause and the packages, never an LLM.
- The entry counts the times it was seen and lists the runs it stopped.
  `lym board list --text` shows the count, so the friction that stops the most runs reads first.
- Triage folds a new note into a released task that has not started and touches the same packages,
  instead of making a task of its own, keeping `beam.triage_cadence` at `immediate`.

## Open

The operator is weighing the design (2026-12-18); nothing is built until they decide.
