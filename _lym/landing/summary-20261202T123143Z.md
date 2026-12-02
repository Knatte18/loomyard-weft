# The overview lists each implementer batch with its cards, state and time

While Webster or Weaver implemented a plan, the run overview showed only `Weave · <implementer>` and the time in the row.
Nothing told which batch was running, which had finished, how long they took or how many remained.

Under a run whose child stands at the Weave row, the overview now draws how many batches are done and left,
then one line per batch with its number, its state, its time and its cards:

```text
  my-task  running  6.17 Weave · Weaver  1h00m  pass in flight
    batches: 1 of 4 done, 3 left
    01  done 14m         01-a, 02-b
    03  running 20m      03-c
    04  asks the parent  04-d
    05  waits            05-e
```

Both implementers show the same lines, since they are read from the run-plan state each records.

## What changes

- `runplan.BatchState` gains `begunAt` and `endedAt`.
  `begunAt` is when the batch's first attempt started.
  Every record that replaces the batch's carries it over, so a Webster recovery or re-begin still times the whole batch.
  `endedAt` is stamped when the batch turns terminal.
  `BatchState.MarkTerminal` sets the terminal flag, the status and `endedAt` together,
  and `runplan.CarriedBegunAt` picks the start a replacing record keeps.
- Webster stamps `begunAt` in `begin-batch` and recovery spawns.
  It stamps `endedAt` at every terminal write: record, recovery terminal, re-check and batch failure.
  Weaver stamps both when it begins a batch and when an attempt, or a re-entry with no spawn, records the batch done.
- `runplan.Progress` reads a state into one entry per batch.
  The recorded partition's batches come first, in execution order, then any record the partition lacks, by number.
  Each entry holds the batch's cards (the begun set once it has a record), whether it is begun and terminal, its status and its times.
  A record written before the new fields existed falls back to its `spawnedAt` as the start, and shows no end time.
- `battencli`'s `pairImplementer` returns the run-plan state beside the implementer.
  The overview's poll takes the batches from it while the child stands at the Weave row,
  and `RunCells.Batches` carries the drawn lines.
  `DobbyLines` draws them under the run's line, so `lym beam status` prints them too.
- Batch states:
  - `done <took>`, or another terminal status such as `failed <took>`;
  - `running <elapsed>` while the child's row runs;
  - `stopped` for a begun batch while the child's row does not run;
  - `asks the parent` for a batch waiting on an answer;
  - `waits` for a batch not begun.
  A batch counts as left until it is done.
- `docs/overview.md`, `contracts/specs/implementer-spec.md` and the `runplan` package doc describe the batch lines and the two stamps.

## Design decisions

- The read sits in `runplan` beside the batch records both implementers embed, so neither implementer has code of its own for the display.
- A start carried across replacing records, rather than the existing `spawnedAt`.
  Webster's recovery timeout runs from `spawnedAt`, which each recovery resets, so that field cannot time the whole batch.
- A failed batch counts as left, since Webster recovers it and Weaver retries it.
- The overview shows the batches only, not the implementer pane.
  The pane lies outside the entry's idea, which places the lines under the implementer row in the overview.

## Check by hand

- Batch lines are not cut to the pane's width.
  A batch of many cards with long slugs draws a long line.
- Weaver regroups pending cards at each begin under the `dag` profile.
  The lines for waiting batches follow the latest grouping, so their numbers and cards can change while the row runs.

## Merge danger

**Door:** one-way
**Blast radius:** runplan
