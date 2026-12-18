# Keep a halt note's line structure and cut a log tail at a line

A halt note quoted a gate's stop report as one run-on line.
Its log tail began mid-path because it was cut on bytes,
and the budget finding and failed-runs lines were buried among passing-test output.
The way forward the report names, reading each package's budget finding line, could not be followed from the note.

Closes #505

## What changes

- **Verify findings (`internal/loomshed`).**
  When the log names no failing test, the tail it quotes starts at a line boundary:
  a cut that lands inside a line drops that line's start.
  A `Failure lines:` section now comes ahead of the tail.
  It holds each budget finding and the gate's closing `gate test: failed runs:` line.
  When the stop is on budget findings alone, the lead sentence already names the findings, so they are left out of the section.
  The red-first gate's log tail shares the same cut.
- **Bounce budget halt (`internal/shedengine`).**
  A Stuck routed onward by its row's `OnStuck` edge now keeps its trimmed reason on its history entry with its line breaks.
  A budget halt that names that Stuck as its cause sets `HaltReport`.
  The report opens with the halt and its way forward, then quotes the routed-in producer and its reason whole.
  The status file's error and the result's `Reason` still hold the halt on one line, as before,
  so every reader that matches the `bounce budget exhausted` prefix is unchanged.
  The halt note already quotes `HaltReport` when a blocked step gives one, so the note now keeps the report's lines.

## Design decisions

- The one-line reason stays the persisted status error and the step's `Reason`.
  Only the halt report carries line breaks, which keeps the status file and the run-relay lines one line each.
- The history entry's `reason` field keeps the same JSON key, but its value can now hold line breaks.
  An older binary that reads such an entry quotes it into its own budget halt reason with the breaks in place.
- The issue's quote also shows a test name cut with `...`.
  No cut of that kind sits on the halt note's path in the current code, so this change makes none.
- The `internal/loomshed` cost baseline was raised with `lym gate baseline raise`, as the parent answered.
  Its tier1 CPU time on septim measured 6.9 s with 823 git calls before this change, against a baseline of 4.7 s and 811 git calls.
  This change adds one in-memory table row and no process or git call.

## To check by hand

- Read the halt note of the next run that stops on a bounce budget after a gate failure,
  and confirm the routed-in reason keeps its lines.

## Merge danger

**Door:** two-way
**Blast radius:** shedengine
