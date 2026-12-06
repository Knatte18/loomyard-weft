# Autonomy module: run posts reach the orch as one [autonomy] mail

Every dobby now runs a new `internal/autonomyengine` module once a tick.
A run's level-dependent lines reach the orch only through the module's one-line mail, at `halts` and `full`.
The orch can therefore behave the same at every level without reading one.
At `off` nothing changes: posts and dobby lines reach the orch as before.

## What changes

- **Module.**
  Each dobby, the prime's and every beam's, runs the module over the runs under its own worktree.
  It signs as the creel program `<shortname>:AUTONOMY`, or `<shortname>:<slug>:AUTONOMY` for a beam, built through `internal/agentname`.
  Its items come from its creel mailbox and from the dobby's own lines to the orch, which every dobby `Post` seam now hands to it:
  run notices, chase, triage, intake, gate-hold, report and run-watch lines, landing lines, and the piecer's and triage agent's lines.
  The `Orch` and `RunNotices.Post` seams still return `ErrNoOrchStrand` when the orch has no recorded strand.
- **Dispatch.**
  For each item the module asks `stopclass.Decide` at the level read when it takes the item.
  Verdicts `orch`, `operator` and `held`, items no row covers, and cold-agent hand-ons are mailed to the orch.
  Every action records a `lym-settle` hub event naming the module as actor.
  Executors for the cold agents the module would start itself are not built here:
  those items reach the orch through the mail under the rows as they read today.
- **Mail.**
  Each mail is one line opening `[autonomy] <kind> <slug>:` and naming a file under the worktree's `.lym/autonomy` directory.
  The file holds an instruction rendered at call time from the stencils in `contracts/stencils/autonomy`, one per item kind and verdict.
  Under it, the original message is quoted as data with its sender named, in a fence longer than any backtick run in the message.
  A run notice is quoted without its `; autonomy: <level>` stamp.
  The mail carries the original's run and topic tags; a question's forward carries no topic.
- **Reply relay.**
  The orch answers with `lym creel post --reply`, and the module relays the answer to the original's sender as a reply signed as the module.
  The reply's instruction names the orch as author, and the answer is quoted under it as data.
  Forward ids map to original ids in a tolerant record written through `internal/state`, so a dobby restart between forward and reply still relays.
  A reply whose asker is gone, or whose run left this dobby, is dropped with a log line and a `lym-settle` event.
- **Reroute.**
  `stopclass` gains the `autonomy-route` row: `none` at `off`, `lym` at `halts` and `full`, unread column `full`.
  `internal/orchroute` gains one rule over `Asker`, `FromPair`, `From` and `Destination`.
  A post that names a run's task slug resolves to the module of the dobby driving that run, while the slug's level gives `lym`,
  and that dobby is live with a tick record younger than `autonomyengine.StaleAfter` (five minutes).
  The tick record stands for the module's program having read; the rule reads no receiver state from creel.
  A post whose run is a beam or the prime itself, and a run whose parent is another run, resolve to the orch as before.
  Only the receiver changes; `lym loom decision add --by parent` still takes only an orch on the run's chain.
- **Run tags.**
  Every `orchcli` notice path for a run sets `PostTags.Run`, including `NotifyAsker` and `NotifyFrom`, whose callers in
  `burlercli`, `loomcli`, `webstercli`, `reedcli` and `adoptcli` now pass the run's slug, and `beamcli`'s empty-tag `NotifyRunFrom` sites.
- **Creel.**
  A question a module's program holds counts as its asker's open question, so the asker's turn end stays held until the relay.
  New program-only verbs settle a held question unanswered (`settle-unanswered`) and mark held posts as still tended (`mark-held`).
  `GoClient.Reply` and a log read filtered by forward id support the module's relay and its unanswered-forward check.
  `PostTags.Fallback` records the orch strand a rerouted post would have reached.
  A new sweep moves a post to that strand once its last mark, or its arrival, is older than `StaleAfter`.
  This covers a stuck module and a dead dobby alike, so neither widens what is settled without the operator.
  The knock-off still reads the original question by its asker, and a chase line for a forwarded question adds no module item.
- **Supporting changes.**
  `lymdirs.AutonomyDirName` names the module's directory, `docs/overview.md` and `PATTERN-lym-files` mention it,
  and `beamcli` wires the module into the dobby's per-tick work (`dobbyautonomy.go`).

## Design decisions

- The reroute goes to the module of the run's own dobby, never to the orch the parent walk would reach, because that dobby lists the run.
- Staleness is decided in two places that use one constant: `orchroute` stops rerouting, and creel's sweep moves what is already held.
- A forwarded question carries `--expect-reply` so creel chases it on a strand holder; creel never chases the original a program holds.
- Neither the module nor `orchroute` compares a level; both ask `stopclass.Decide`, so `TestAutonomyLevels_ComparedOnlyInStopclass` still holds.
- Only a stencil's instruction is the module's own text; quoted messages and relayed answers are data under it.

## Tests

- `internal/orchroute`: a table of run posts resolves to the module's name or the orch strand by level, liveness, tick age, sender and beam.
- `internal/autonomyengine`: mail shape and quote fence, relay across a module restart, held turn end, unanswered settles, and chase lines.
- `internal/creelengine` and `internal/creelcli`: program-held open questions, the new verbs and the fallback sweep.
- `internal/beamcli` (`TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy`) and `internal/orchcli`: a dead-driver run notice reaches the orch through the module at `halts` and directly at `off`.

## To check by hand

- Fallback sweep: the test for the carried fallback's `markedAt` is missing (`internal/creelengine/fallback.go`).
- Dobby lines handed to the module lose their topic, so a newer notice of the same topic no longer supersedes an unread older forward.
- A dropped beam is not checked for a pending relay (`internal/autonomyengine/relay.go`).
- A failed first run listing can settle forwards that are still live (`internal/autonomyengine/relay.go`).
- One message that fails in the module can block the rest of the mailbox (`internal/autonomyengine/mailbox.go`).
- A forward can lose the run tag of its original.
- The kind stencils' rules contradict the operator and held frames in places (`contracts/stencils/autonomy`).
- The run-notice stencil's rules name the level stamp the module strips from the quote.

## Merge danger

**Door:** two-way

**Blast radius:** orch

A revert restores the old routing; the module's files are caches and the added creel request fields are optional.
A wrong rule misroutes every run post and notice at `halts` and `full`, and a wrong sweep moves held posts to an orch strand.
