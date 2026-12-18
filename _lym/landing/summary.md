# Run the run machinery at every autonomy level

`beam.autonomy` used to decide whether the machinery that keeps a run going worked at all.
Below `full` a hub had no piecer, no nudge, no knock-off post for a standing stall and no re-run of a transient landing failure.
The arbiter also settled less, and a question from a run's agent had no answerer.
None of that is a decision about what the operator wants, so it now runs the same at `off`, `halts` and `full`.

## What changes

- **The settlement table loses its run-machinery rows.**
  The arbiter, `landing-rerun`, the stall chain, `knock-off`, the autonomy module's relay, `beam-drained` and `file-recurring` ask no level.
  A leftover `beam.autonomy_cells` entry of a removed row is skipped with no error.
- **The orch settles a run's stops as one rule.**
  The rows for resuming, deciding, accepting, holding, filing a scope change and promoting a Sketch are gone.
  `contracts/orchrole/orch-role.md` states the rule, and what the orch reports in its pane.
  Giving a run up (`cancel`) and taking one over (`adopt`) keep their rows.
- **`lym loom circling accept` no longer refuses a round** over an open BLOCKING finding, a red gate or an unreadable input.
  That refusal hung on the verdict `held`, which is gone.
  The bounds left are the arbiter's own rules and the orch's report of each such accept.
- **A run that waits on the operator's approval halts as an operator step.**
  A launch refused until someone runs `lym tenter approve` used to reach the tackler, and then the orch as an unnamed stop.
  The refusal now carries the kind `operator-approval`, in the run's status and in the step envelope's new `refusal` key.
  The driver hands the stop back at once.
  The autonomy module holds the run with a note naming the step.
  The Slack post carries the whole step and the commands that lift the hold and resume the run.

## What a hub below `full` will notice

- Stalls are nudged, pieced and chased, and one that outlasts its second chase is posted to Slack.
- The warning that Slack cannot reach the operator now shows whenever the dobby watches a run.
- The dobby's lines arrive as `[autonomy]` mails that name a file, also at `off`.
  They no longer carry a level stamp.
- A review round past its budget with an open BLOCKING finding goes to the arbiter.
  The Bouncer's soft-cap rule no longer settles it.

A hub at `full` gets one new behavior: the arbiter may accept a round past its budget
when the gate is green, every input reads and the fixer deferred each open BLOCKING finding.

## Design decisions to check

- `blocking_escalates` defaults to true on a Bouncer row.
  A row can still set it false, which keeps the soft-cap rule there.
- The `operator-approval` kind is classed ahead of any transient class the same error carries.
  A retry cannot give the approval, so such a stop is never retried.
- A round still held after its one extra round past the hard cap goes to the run's parent.
  No escalation is the operator's alone any more.
  Records an older build marked that way still read as being at the hard cap.
- The intake and triage seams still pass the level a line was drawn at, though the mail no longer shows it.
- The rows `orch-wake`, `discussion`, `raddle-proposal` and `drift-judge` stay, so those four still depend on the level.

## Tests

A new flow test, `internal/dobbyengine/stallchain_test.go`, drives an idle run and a dead driver at `halts`
through the piecer and the chases to the Slack post.
Many existing cases only checked that a mechanism stayed off below some level.
They are removed, and the commit messages list them.
The change adds no test to `internal/tenting` or `internal/testkit/envkit`:
it adds one error type to the first and drops two fields from a fake in the second.

## Merge danger

**Door:** two-way
**Blast radius:** runs
