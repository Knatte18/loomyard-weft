# Prune the autonomy module's forward files and answerer directories

The autonomy module wrote one forward file per item under `.lym/autonomy/forwards/`
and one directory per answerer under `.lym/autonomy/answerers/`, and removed neither.
On one hub the forwards directory held 438 files after four days, and the answerers directory 49 directories.

Each `Tick` now ends with a prune step, in `internal/autonomyengine/prune.go`:

- A question's forward file goes as soon as its relay entry is dropped: on a relayed answer, a settle, a move, or a dropped reply.
  The relay entry now records the file's path (`relayEntry.Path`), and `removeForward` removes the file with the entry.
- Any other forward file goes once its last write is a week old (`forwardRetention`).
  A file a live relay entry still names stays past the bound, since its question still waits on an answer.
- An answerer's directory goes once no answerer entry in the relay record names it.
  That covers an answered question, one handed on, one dropped, and a directory left by a start that failed before its entry was written.

## Design decisions

- **No settle for non-question items.**
  The module sees a settle only for a question.
  A run post, notice or offer is mailed and read whenever the reader chooses, so for those files the retention bound is the only removal.
  A week bounds the directory, and still leaves a file in place for a reader that was away for days.
- **The module's own tick does the sweep.**
  The module runs on every tick of its daemon, so its tick is the routine sweep; no separate cleanup verb is involved.
  A module that crashed between writing a file and settling it removes the leftover on its next tick past the bound.
- **Answerer directories need no age bound.**
  The relay record lists every answerer in flight, so any directory it does not name is dead and goes at once.
  The prune runs last in the tick, after the answerers are settled, so a verdict is read before its directory goes.
- **Entries written before this change** carry no path.
  Their files are removed by the retention bound instead of with the entry.
- **A forwards path that is no directory** is treated as holding nothing to prune.
  The forward write that needs the directory already reports that failure.
- `docs/research/bug-hunt-sessions.md` listed the never-pruned forward files among its unfiled faults.
  Its preamble and index entry now record that fault as fixed.

## Tests

`TestModule_RelaysAQuestionThroughTheOrch` now checks that a relayed question's forward file is removed.
It also checks that, once past the bound, a run post's file goes while an open question's file stays.
`TestModule_AnswersAQuestionAtFull` checks that a stray answerer directory goes on the next tick,
and that the answerer's directory goes once its answer is relayed and once it hands its question on.
The tests set file times relative to the fake clock, so the retention check never depends on the wall clock.

## Merge danger

**Door:** one-way
**Blast radius:** autonomy
