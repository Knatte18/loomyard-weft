# Have the piecer's nudge verb wait for the agent's reply and print it

The dobby nudges an agent and reads its reply itself only before idle and row-overrun chases.
Every other stop it hands to a piecer (a dead driver, a missing arbiter, a failing gate or verify, an unsettled halt) left the piecer to nudge with a bare `lym creel post` and then read the message journal to find the reply.
The piecer's `nudge` verb now posts with `--wait-reply --timeout <wait>`, so creel's own waiting post prints the reply, or says none came, in the verb's output.

## Changes

- `internal/dobbyengine/piecer.go`: the `nudge` verb's wording takes the wait as a third format argument.
  `startPiecer` sets the wait to half of `beam.piecer_timeout_min`, leaving the piecer the other half to act on what it read.
  `PiecerPrompt` reads its stencil with `stencilstore.ReadForEngine`, so engine blocks in it are worded for the launch's engine.
- `contracts/stencils/beam/beam-template-piecer.md`: the piecer asks an agent through the `nudge` verb when it holds that verb, and falls back to `lym creel log` without it.
  It runs `nudge` in the foreground with the engine's hour-long tool timeout from the `foreground-timeout` engine block, so the tool does not cut the wait short.
- `internal/dobbyengine/doc.go`: the piecer section says what the nudge verb now does.
- `internal/dobbyengine/piecer_test.go`: `TestPiecer_RunNotice` asserts the launched prompt carries the waiting post with a five-minute timeout for a ten-minute piecer, and the Claude tool-timeout phrase.

## Design decisions

- Of the two ways to close the gap, this change makes the piecer's verb wait, rather than putting the remaining stalls under the dobby's own nudge.
  The dobby's nudge keys on a running child's row visit, and a driver, arbiter or unsettled stall is a run with no live agent at its row to nudge.
  The verb's wait covers every stop a piecer takes, whichever agent the piecer judges worth asking.
- The wait derives from the piecer's own time limit instead of adding a setting, so a shorter `beam.piecer_timeout_min` shortens it with no second key to keep in step.
- The quiet run notice is left as it is: while the dobby's nudge takes the idle stall the notice is held back from every piecer already, and the episode reaches a piecer through its stall.

## Merge danger

**Door:** two-way
**Blast radius:** piecer
