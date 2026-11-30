# Dobby posts severe halts to Slack and chases unsettled stalls

Under `beam.autonomy` true or full, a halt the settlement table makes severe reached the operator only if the orch relayed
it, so a slow or stopped orch left it unreported.
No timer bounded how long a halt, a dead driver or an agent's question waited.
The dobby now posts those halts itself and chases the orch about stalls, and the Slack relay mentions the operator.

## What changes

- **Halt facts.** The dobby's read of a run's child carries `class`, `settle`, `halts_at_row` and `halt` of the current halt.
  They come from the halt entry the driver's stop record names, or from the stop record when it names none.
- **Severe post.** A halt with `settle: operator` is posted once to the hub's Slack program, under the dobby's program name,
  as `[operator] severe halt <slug> <key>: …`.
  It does not depend on a recorded orch strand, and a restarted dobby does not post it again.
- **Stall chase.** A stall is a `settle: orch` halt that still stands, a running child whose driver is dead past its respawn
  cap, or a creel question from a run's agent that is neither answered nor settled.
  After `beam.halt_chase_min` minutes (new key, default 10, at least 1) the dobby's orch gets one `[dobby chase]` line.
  A halt chase names `lym loom resume` when the run's decision record was written after the halt.
- **Stall post, `full` only.** A stall still standing one more interval after its chase is posted to Slack as severe.
  If the orch's slack button is off or unreadable, the orch gets the line too, retried until it lands.
  A chase that finds no orch strand counts as sent under `full`; under `true` it is retried.
- **Pauses.** A pause, the orch's hold included, stops chases, stall posts and stall reminders.
  A stall not yet chased counts its interval from the lift, one that opened under the pause included.
  A stall already chased gets nothing further, even after the lift.
- **Creel.** A new Go-client verb, `open-questions`, lists the open questions of the hub's strands with sender and send time.
- **Reminders.** While the operator is away, the wait reminders also cover each open severe post at
  `slack.remind_after_min`, without the prefix that triggers a mention.
- **Reach warning.** While a running run is under `true` or `full` and the orch's slack button is off or no operator is
  configured, the dobby warns the orch once per episode and names the way forward through `lym slack`.
- **Mention.** The relay mentions the configured operator on a post whose first line opens
  `[operator] severe halt <slug>`, from an orch or a program, and on no other post.
  A repeat for the same slug and key within `slack.remind_after_min` mentions no one.
  A keyless post dedups only against an earlier keyless post of its slug.
- **Orch role.** The orch relays only the severe halts it classifies itself, never one whose notice reads
  `settle: operator`.
  While its slack button is off, it relays those and each severe stall line in its pane.
  Under `full` it leaves a halt with no settling action open to the stall post.
  It still files the bug of a `settle: operator` third halt at a row.
  `contracts/orchrole/orch-role.md` lists the new lines the dobby sends it, and
  `docs/research/orch-unattended-rules.md` records what is now built.

Under `beam.autonomy` false, nothing is posted or chased.

## Design decisions

- The record of posts and chases is kept in the dobby's state record.
  It outlives a pause, a cancel under way, and a failed read of the child status, stop record, autonomy level or pause
  record.
- A post ends when the run leaves its halt, or its stall ends or is held.
  A halt stall ends at any transition, a driver stall at a revive and a question stall at its answer or settle.
- A halt stall starts at the child status's write time, not at the dobby's first sight of it.
- A dead-driver stall is keyed `driver-<row>-<unix seconds>`, so a revive and a later death at the same row are separate
  stalls.
- A question an orch strand asked is not chased.
- The chase detects a parent decision by the decision record's modification time alone, so any later write of that file
  counts.
- The relay's mention memory lives only as long as the relay process.
  A restart can mention a halt once more, and never loses a mention.
- A dedup window that does not read counts as none, so the operator is mentioned.

## To check

- In `internal/dobbyengine/severe.go`, a run left out of a listing, or a respawn memory or driver lock that does not read,
  can drop the record of posts and chases without an end event, and so repeat a post or a chase.
- No test drives a stall that opens while the run is listed paused.
- The tests use fakes for Slack: check by hand that a severe-halt post notifies the operator's phone.

## Merge danger

**Door:** one-way
**Blast radius:** hub
