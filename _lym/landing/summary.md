# Keep Slack to operator decisions, ready merges and a silent orch

Most of what reached Slack was something the operator could not act on from there, or something the orch settles on its own.
Slack now carries what needs the operator's decision and can be answered in text, pull requests ready to merge,
and word that the orch has stopped answering, which takes a step at the machine.

## What changes

- **Repeating halts.**
  A third or later halt at one row goes to the orch, which relays it only when it cannot settle it.
  Owner halts and `operator-step` halts stay the operator's,
  and the `pause` and `driver-not-parked` waits stay lym's.
  On any other repeating halt, lym uses neither its own settle nor the landing re-run.
- **Stalls and unanswered questions.**
  They are chased to the orch for as long as they stand, and are no longer posted after the second chase.
  Slack gets one post per silence of the orch: it has been down or has left mail unread
  for `beam.halt_chase_min` awake minutes, and a stall has stood that long past its second chase.
- **Steps at the machine** get a user note on the board, with no post and no reminder.
  This covers `operator-step` halts, a run waiting at `Sampler-Session`,
  and a failed action or forgotten draft of a script with `operator_release`.
  The `Sampler-Session` and action notes close once the run or action moves on.
- **Raddle splits.**
  The orch approves them and posts nothing, and the `split ready` knock-off kind is removed.
- **Remote Control.**
  A message sent through it no longer ends the operator's away; a line typed at the machine still does.

The orch role files and autonomy instructions state the same rules.

## Design decisions

- **A silent orch is read from creel.**
  The new `unread-since` verb answers when the oldest mail a strand has not read was sent.
  An orch that reads its chases and leaves a stall standing is chased on, and nothing is posted.
- **The dobby also takes up `operator-step` halts.**
  `Relay.HoldOperatorStep` runs on each probe tick, so a hand-back that never reached the relay still holds the run
  and files the note.
- **A prompt's origin comes from the session's transcript**, since the hook input does not name it.
  A `queued` entry with `queueSkipSlashCommands` true is Remote Control.
  Both fields are Claude Code's own and undocumented; a prompt without the mark, or an unreadable transcript,
  counts as typed at the machine.
- **A prompt the transcript does not hold yet leaves away on** and is decided at the turn's end or the next prompt,
  from the orch's pane alone.
  A Slack message written meanwhile keeps the operator away.

## To check by hand

- The `halt_chase_min` comment in `internal/dobbyengine/template.yaml` tells the operator when a stall is posted.
  Check it against `internal/dobbyengine/orchsilence.go`.
- An `operator-step` halt whose hand-back never arrives still gets its hold and user note.
  Check `knockOffRun` in `internal/dobbyengine/knockoff.go` and `HoldOperatorStep` in `internal/relayengine/held.go`.
- A run waiting at `Sampler-Session` gets a user note in place of a reminder.
  Check the note's filing and close in `internal/dobbyengine/rownote.go`.
- A Slack message written while a prompt is still undecided keeps the operator away past the turn's end.
  Check `WriteAway` in `internal/slackengine/away.go`
  and `awayOnOperatorMessage` in `internal/slackengine/inbound.go`.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` was not run.
  Run that test in `./cmd/lym`.
- `TestPromptOrigin_Contract` in `internal/shuttleengine/claudeengine` is run by hand only and was not run.
  First send `origin contract: remote` from another device to a session with Remote Control connected,
  and type `origin contract: machine` at the machine.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
