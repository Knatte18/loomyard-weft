# Label tenter starts and alert a prime only on its own hub's starts

On the shipped agent policy, every hub on a machine appends to one proxy events file, `~/.local/state/tenter/lym-agent-events.jsonl`.
So each hub's prime dobby sent its orch a budget alert for every hub's starts.
An alert could name only tenter's random start id, and it had to say that the start might belong to another hub.

tenter v0.17.0 adds `tenter run --label <text>` and writes the label into every proxy event of the start.
This change moves to that release, labels each tented start of a hub, and makes the alerts read the label.

- **tenter v0.17.0.**
  `go.mod` and `go.sum` move from v0.16.0, and both of lym's own event writers pass an empty label to the new `NewEventWriter` argument.
  The `lym tenter run` usage pin and the tenter version that `RequiredLayerMissing` cites are updated to match.
- **The label.**
  `tenting.StartLabel` forms `<hub>/<run or strand>`, where the hub is the hub directory's name without `-LYMHUB`.
  `tenting.ParseStartLabel` reads a label back.
  `Confinement.Label` renders as `--label` both in an argument list and in a pane line, and `Unwrap` reads past it in a stored line.
  `shuttleengine.AgentConfinement` sets the label to `<hub>/<worktree directory>` on every start it resolves, so a code run is labelled with its run's slug in a task worktree.
  A session's launch and revival set `PaneStrand`, which labels the start `<hub>/<strand>`.
- **The alerts.**
  The prime dobby passes over a budget event whose label names another hub.
  The alert for a labelled start names its strand or run and its hub, for example `tenter start S3 of lt:fix-x:darn in hub loomyard, read from …`.

## Design decisions

- A session's strand name only exists once the pane is added, which happens after its launch line is built.
  So the pane line's label is `'<hub>/'"${LYM_STRAND_NAME}"`, which the pane's shell expands from the strand name that the pane exports before the line runs.
  An argument list has no shell to do that, so `Argv` passes `Label` unchanged.
- A code run has no strand of its own, so its label names the worktree directory.
  That is the run's slug in a task worktree and the prime's name in the prime.
  The operator's own tented session, which resolves its start through `AgentConfinement`, gets that label too.
- An event with no label still gets an alert from every hub, with the old wording that the start may be another hub's.
  An older lym, or another caller on the same policy, makes such starts, and dropping their alerts would hide spent budgets.
- tenter refuses a label longer than 256 bytes or one with a control character.
  So `StartLabel` drops control characters and cuts the label to 256 bytes on a character boundary, which keeps an odd directory name from refusing every start.
  The pane form's strand name is not cut, since agent names are far shorter than the limit.
- Host git children (`tenting.ForHostGit`) are not labelled: they run outside every session and do not go through `AgentConfinement`.

## To check by hand

- On a Linux machine with `shuttle.tenting` on, launch a session and check that tenter accepts the start.
  Then check that `lym tenter events` shows `label=<hub>/<strand>` on that start's events, and `label=<hub>/<worktree>` on a code run's.
- With two hubs sharing the events file, a budget event from one hub's start should alert only that hub's orch.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
