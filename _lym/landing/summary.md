# Split the run relay from the autonomy module, with operator user notes

The part of each dobby that brings a run's posts and the dobby's lines to the orch is now its own package, `internal/relayengine`, signed `<shortname>:RELAY` or `<shortname>:<slug>:RELAY` and kept under `.lym/relay/`.
It runs at every autonomy level, as before: forward files, the relay record, the answerer, the hold on a `settle: operator` halt, the drop of a stale escalation or halt line, and the held-turn batching.
`internal/autonomyengine` is rebuilt as the module that does full autonomy's board work, and runs only at `full`.
A run waiting on a step only the operator can take, such as `lym tenter approve`, now reaches the operator on the board as well as by Slack.

## What changes

### The run relay

- `internal/orchroute` and creel's parent resolution route a run's post to the relay while its tick record is fresh, and straight to the orch when it is stale.
  Creel's fallback sweep and the tended mark use `relayengine.StaleAfter`.
- The relay mails the orch `[relay] <kind> <slug>: <path>` lines; the module keeps `[autonomy]`.
- At its first tick after the upgrade the relay takes over what an older build's autonomy module left under `.lym/autonomy/`:
  - it removes the old `tick.json` first, since an older binary's route reads it as a live relay;
  - it moves the old relay record's forwards, answerers in flight, held halts and waits into its own record, and removes the old `relay.json` last, so a takeover that fails part way is taken up again;
  - it hands the old record's `Offered` and `Pending` draft offers to the autonomy module's cache, under a key the module's first plan read converts, so no standing draft is offered again and each wait keeps its start;
  - it sends a held halt over an escalated round that still owes its hold or line to the orch as one unrelayed line.
- Creel lets only a message's holder answer, settle or mark it, so the relay keeps a creel client signed as the old `AUTONOMY` program.
  It reads that mailbox at the takeover, and on every tick after while a taken-over entry stands.
  It takes only replies and run posts from it, and answers, settles and marks the taken-over originals under the old name.

### The autonomy module

- The dobby builds the module always and runs it only while `stopclass.RunsModule` reads its worktree's level as running it, read each tick.
- It acts only through `lym` verbs run as children under the unscoped `<shortname>:AUTONOMY`, in place of whatever strand name the dobby inherited, and mails the orch through its own creel client.
  Its mail asks for no reply.
- It carries one step, the draft offers: it reads `lym board release-offers` at most once a minute, and reads each task of an offer with `lym board get` just before the offer's mail, dropping an offer naming a task no longer in draft.
- It imports no board, dobby, shuttle, creel-engine or tender package; `TestModule_ImportsOnlyItsAllowlist` pins its import set.
- The release plan moves to `boardengine.PlanReleases`, which `lym board release-offers` calls.

### Operator-only steps

- On a halt of class `operator-step` the relay holds the run, as before, and also files one user note with `lym board upsert`, under its own program name.
  It reads the note's slug with `lym board get` first, so a second notice or a retry files no second note.
  A note it cannot file stays owed and is retried each tick.
- The note's slug, `dobbyengine.OperatorStepNote`, is built from the run's slug and the halt's key, folded to the board's slug grammar and cut with a digest past 32 characters.
- The note's body names the run, the step and the commands that close the note, lift the hold with `lym tender resume <slug>` and resume the run with `lym loom resume`.
- The halt's knock-off now names the note-closing `lym board set-status` command beside the hold lift and the resume.
- The board admits the relay's name for a note carrying the `user` type label only: `checkRelayWrite` in `internal/boardengine/taskguard.go` refuses its net change of any other entry, or of an existing note into a user note, in every board write verb.

### Role text, glossary and patterns

- The orch role reads `RELAY` mail beside the module's.
  An item a module or relay instruction puts to the operator at `full` is relayed as one keyless knock-off per instruction beside its user note, and lym's Slack reminder holds only for a knock-off about a run.
- The glossaries gain the run relay, and the answerer is the relay's.
- `PATTERN-autonomy-module` now covers full autonomy's board work; `PATTERN-run-relay` is new and holds the relay rule.
  `pattern/PATTERN-lym-files.md`, the overview and the triage spec name the new files and senders.

## Design decisions

- A program name such as `<shortname>:<slug>:RELAY` fails `agentname.Parse`, whose role grammar is lower-case, so `boardengine.IsRunAgentSession` never read it as a run agent's.
  The relay's admission is therefore its own check in `taskguard.go` rather than an exception to the run-agent guard.
- `agentname.ProgramRelay` declares `RELAY`, since both the relay and the board's guard read it.
- The module's `lym` children run through the dobby's waited child runner, which finds the binary through `selfexec.LymBinary` and logs each child.
  They are not registered in `internal/runproc`: they are the dobby's own short children, not a run's processes.
- The minute bound on the plan read is held in memory, so a restarted dobby reads the plan at its first tick.
- The old mailbox's sent and dropped lists are kept apart from the relay's own, so a message is never forwarded twice across the takeover.
- The forward-file stencils keep their `autonomy-*` names; the relay and the module both read them.
- The module's forward files go under `.lym/autonomy/forwards/`, which also holds the old module's files; the module removes any of them a week after its last write.

## To check by hand

- The takeover is covered by `TestRelay_TakesOverTheOldModulesRecordAndMailbox` over an in-process creel store.
  No hub upgraded from an older build was run through it.
- The board's admission of the relay is covered by rows of `TestTaskCreationGuard`; no relay note was filed on a live board.

## Merge danger

**Door:** one-way
**Blast radius:** dobby
