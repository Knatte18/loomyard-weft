# Dobby posts severe halts to Slack and chases unsettled stalls

Under `beam.autonomy` true or full, a halt the settlement table makes severe reached the operator only if the orch relayed it, so a slow or stopped orch left it unreported and no timer bounded how long a halt waited.
The dobby now posts those halts itself, chases the orch about stalls, and the Slack relay notifies the operator.

## What changes

- **Child read.** The dobby's read of a run's child carries the halt facts (`class`, `settle`, `halts_at_row`, `halt`) of its current halt.
  They come from the halt entry the driver's stop record names, or from the stop record when the stop left no entry.
  A running child, a stop record whose open stop is not the status's current stop, and a fold that cleared the entry's facts read none.
- **Severe post.** For a run under `true` or `full`, a halt whose verdict is `operator` is posted once to the hub's Slack program, under the dobby's program name, as `[operator] severe halt <slug> <key>: …`.
  The post does not depend on a recorded orch strand.
  The dobby's state record keeps the posted key, so a restarted dobby does not post it again.
  Under `false` nothing is posted.
- **Stall chase.** A stall is a `settle: orch` halt that still stands, or a running child whose driver is dead past its respawn cap.
  A stall that stood `beam.halt_chase_min` minutes (new key, default 10, refused under 1) gets one `[dobby chase]` line to the dobby's orch.
  A halt chase names `lym loom resume` when the run's decision record was written after the halt.
  Under `full`, a stall still standing one more interval after the chase is posted to Slack as a severe halt with the stall's key.
  While the orch's slack button is off, that line also goes to the orch.
  Any transition, a pause (the orch's hold among them) or a revived driver ends the stall, and a paused run is never chased.
- **Reminders.** While the operator is away, the wait reminders also remind of each open severe post at `slack.remind_after_min`, without the prefix that mentions the operator, until the post's end event.
- **Reach warning.** While any run's level is on and the orch's slack button is off or no operator is configured, the dobby warns the orch once per episode, naming the way forward through `lym slack`.
- **Operator mention.** The Slack relay mentions the configured operator on a post whose first line opens `[operator] severe halt <slug>`, from an orch or a program.
  A repeat for the same slug and key within `slack.remind_after_min` mentions no one; a keyless post dedups only against an earlier keyless one of its slug.
  Every other post mentions no one.
- **Role text.** `contracts/orchrole/role-autonomy.md` now has the orch relay only the severe halts it classifies itself and never one whose notice reads `settle: operator`.
  While its slack button is off, the orch relays those halts and each severe stall line in its pane.
  The text also says how to settle a `[dobby chase]` line, and that under `full` a halt with no settling action is left open to lym's stall post.
  The orch still files the bug of a `settle: operator` third halt at a row with `lym selfreport create`.

## Design decisions

- No chase is built for an agent's open question in creel.
  It needs a creel probe that tells an open question apart from an unread reply, which does not exist yet.
  The chase covers the two run stalls, a halt and a dead driver, and the research note records the gap.
- "A parent decision after the halt" is read as the run's decision record having been modified after the stall began.
  Recording a decision rewrites that file.
- A halt stall starts at the child status's write time, so the chase interval counts from the halt rather than from the dobby's first sight of it.
- A dead-driver stall is keyed `driver-<row>-<unix seconds>` by its first dead reading, so a revive and a later death at the same row are separate stalls.
- The relay keeps its mention memory in memory for the life of the relay process.
  A relay restart within the window can mention the same halt once more; that costs one extra notification and never loses one.
- A read of the dedup window that fails is treated as no window, so the operator is notified rather than missed.

## Tests

- `internal/dobbyengine/severe_test.go`: the operator-verdict post under each level, a second halt's own post, no repost after a restart.
  It also covers the halt and dead-driver chase with its timing, the decision-after line, the `full` stall post and its line to an orch whose button is off, and the end events (transition, pause or hold, revive).
  It also covers reminders stopping at the end event, and the reach warning once per episode and again after the cause returns.
- `internal/dobbyengine/config_test.go`: `beam.halt_chase_min` resolves, and 0 is refused naming the key in full.
- `internal/battencli/dobbynotice_test.go`: the child read's halt facts from the halt entry, from the stop record, and none after a fold, a transition, a closed stop or for a running child.
- `internal/slackengine/severemention_test.go`: the mention from an orch and a program, the dedup by slug and key within the window, the keyless rules, and no mention on other `[operator]` lines and reminders.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
