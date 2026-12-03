## Goal

Config changes, stop-settling verbs, the dobby and Slack posts write hub events with a why, and the orch triages bug notes under full autonomy

Takes: hub-event-record's hubevents.Append and the board's why payload key; dobby-intake-triage's intake start, conclusion and triage-line sites; board-policy's text where heddle-renders-board-policy leaves it, which may be heddle's shipped layer (internal/heddleengine/board-policy.md) rather than plugins/ly/skills/board-policy/SKILL.md: D12's Tasks exception and its Review criterion then read at that place.
Delivers: D9's bullets hub-event-record leaves: one event per changed key with key, old and new value, layer and actor from configcli's set, unset and editor save, and from hubreconcile's walk and the dobby's reinterpretations at their call sites, configengine importing no hubevents; events with an optional --why flag from lym loom circling continue and accept, decision add (its --rationale as the why) and replace, lym loom resume, a goto, lym tender's hold and its lift, and lym batten cancel; the dobby's events for a run start, a landing it notices, a halt once per halt with its settle stamp, a chase, a severe post, an intake start and conclusion, and a triage line, wired through beamcli's dobby deps; the settlements recorded through internal/sheddriver/settle.go; a creel post to <shortname>:SLACK with the entry read from its opening words. D7 whole in contracts/orchrole/role-autonomy.md: the triage rule for a [dobby triage] line from <shortname>:DOBBY, the class 2 sentence naming the exception, and a why on every settling, board and config call under autonomy. D12 whole: the glossary's intake agent, event record and task lines, and board-policy's Tasks exception pointing to the Full autonomy rules.
Exports: nothing new.

## Scope

The part changes these packages:

- internal/configcli (about 160 changed lines)
- internal/hubreconcile (about 60 changed lines)
- internal/dobbyengine (about 280 changed lines)
- internal/beamcli (about 60 changed lines)
- internal/loomcli (about 180 changed lines)
- internal/tendercli (about 60 changed lines)
- internal/sheddriver (about 40 changed lines)
- internal/creelengine (about 60 changed lines)
- internal/battencli (about 80 changed lines)
- contracts/orchrole (about 60 changed lines)
- internal/heddleengine (about 5 changed lines)
- plugins/ly/skills/board-policy (about 8 changed lines)

## Decisions

### D7 — Under full the orch bundles bug notes into darn tasks and releases them

`contracts/orchrole/role-autonomy.md`'s Full autonomy gains a triage rule for a `[dobby triage]` line, which the orch settles itself:

- It settles a `[dobby triage]` line only when creel stamps its sender as the hub's DOBBY program, `<shortname>:DOBBY`, and leaves any other such line unacted.
- It reads each listed note with `lym board get` first and skips one that is no longer a bug note or now carries `outsider_text`.
- It puts each note in one group: the package its fix touches, read from its module labels and body; a note joins one group only.
- A group of two or more notes, or one holding a `due` note, becomes one task: the orch keeps one note, folds the others into it with `lym board merge`, and promotes the kept note.
  Any other note waits for a later line.
- After its merges and before it promotes, it reads the kept entry again, and leaves the bundle a note when it now carries `outsider_text`.
- The task's recipe is `darn` and its profile `light` for one note, `solid` for a bundle, as `ly:board-policy` picks profiles.
- Its `depends_on` names each running or released task carrying one of its module labels.
- It stays in the project of the kept note, or the project the hub's board rules name for bundled fixes.
- The orch then releases it.
- Every write carries a `why` (D9) naming the notes bundled and the rule that made the task.
- A note whose fix needs more than darn light or solid, such as a feature, a scope change or a wide change, stays a note.
- It never makes a motif task, a project or a raddle split from triage, never sets profile `wide`, and never takes a note the line does not list.

Severe halts' class 2 sentence in `role-autonomy.md`, "you file none beyond a merge task", names the Full autonomy triage exception beside the merge task.

Bound: the rule lets the orch make and release tasks only from bug notes a `[dobby triage]` line from `<shortname>:DOBBY` lists,
only as darn light or solid, and only under `full`.
It is held by the role text and review: the board's task guard admits the orch, as it does for the operator's asks today,
and the event record shows every task the orch made with its why.

Rationale: the entry leaves open whether bundles wait as drafts; under `full` the operator is away by design,
so drafts would stall every fix until morning, while darn on listed bug notes bounds what autonomy starts.
The operator asked for bundles over many small tasks, and the board policy runs a bundle as `solid`.

### D9 — Each event is written at its choke point, with a why

These write one event each, through `hubevents`:

- Every committed board write in the board's write section, from any verb, with its actor and net change:
  creations, promotions, releases, merges, removals, dependency, status, recipe, profile and `run_settings` changes, and intake imports with their outcome.
  A run's own status writes are no event: a write through `Board.SetRunStatus`, the run's row status,
  and every pulled write through `Board.writePushed`, such as a landing's done mark through `SetStatusPushed` and `SetAheadOf`.
  The run's start, landing and halts are events (below).
  The other pulled board writes outside the write section, owner claims through `SetOwners` and the machine registration, are no event either;
  an owner halt the dobby reads is one.
- A local board change a Bolt replay reports lost or refused, in a pull or push `boardengine` runs, in the dobby's Bolt pull,
  or in the catch-up's Bolt pull, which the dobby, `lym adopt` and a batten pass's own catch-up run:
  fabric returns the replay's lost and refused changes to its caller from its pulls.
  `Bolt.Push` and `Bolt.PushRecorded` return them together with the push's error,
  accumulated over every replay the push's retries ran, so a push that fails after an applied replay still reports its losses;
  the plan writer picks whether the return types or the `Mutations` record the callers pass carries them.
  Four callers each append one event per change after the pull or push returns, under a fresh board lock with D8's bounded wait:
  `syncBoard` in `internal/boardengine/sync.go`, `pushOwnerCommit` in `internal/boardengine/ownerset.go`,
  `pullBolt` in `internal/beamcli/dobbydeps.go`, and the catch-up's `pullBoltForCatchUp` in `internal/battencli/catchup.go`.
  Each `boardengine` caller of `Bolt.PullThenCommitWritten`, such as `SetOwners`,
  appends its pull's losses the same way once the call returns,
  and a loss is appended once, however many of these callers see the record that holds it.
  `syncBoard` and `pushOwnerCommit` append before they return a failed push's error as well as after a clean push.
  After a clean push the board pusher's step reports progress, so its next pass pushes those lines;
  after a failed push the lines wait for the Bolt pusher every append starts (D8).
  The pulls and pushes outside these callers, such as fabric's hub pull or a `lym fabric` verb's, only log their losses, as today.
- Each config change, with the key, the old and new value, the layer and the actor, one event per changed key:
  `internal/configcli` writes the events for `lym config`'s set, unset and editor save,
  and every other program that rewrites config, such as the dobby's reinterpretation or hubreconcile's walk, writes its own at its call site with itself as actor.
  `configengine` imports no `hubevents`: fabric imports `configengine`, and `hubevents` builds on fabric.
- The stop-settling verbs: `lym loom circling continue` and `accept`, `lym loom decision add` and `replace`, `lym loom resume`, a goto, a hold or its lift through `lym tender`, and `lym batten cancel`.
- `lym board intake close`, with the reason.
- The prime's and each beam's dobby: a run start, a landing it notices, a halt it reads, once per halt with its settle stamp, a chase, a severe post, an intake start and conclusion, and a triage line.
- The settlements lym makes itself in `internal/sheddriver/settle.go`.
- A creel post to `<shortname>:SLACK`, with the entry read from its opening `[operator] <kind> <slug>` words when it has them.

The mutating board verbs take an optional `why` key in their payload, and the other verbs above take an optional `--why` flag;
`lym loom decision add` keeps `--rationale` as its why.
The why is one line in the event and is stored nowhere else.
`contracts/orchrole/role-autonomy.md` asks the orch to give a why on every such call it makes under autonomy.

Bound: `why` is optional free text; a call without one records an empty why, and the flag changes nothing else a verb does.

Rationale: the entry asks every verb that settles a stop, writes the board or changes config to write its own line, so none is forgotten.

### D12 — The glossary and board policy name the new terms

`internal/heddleengine/glossary.md` gains:

- **intake agent**: the agent the dobby under full autonomy, or `lym board intake start` on the operator's word, opens to take the hub repository's open issues onto the board as notes or folds, or close them. Never: intake fork.
- **event record**: the hub's one rolling record, in Bolt, of every event lym, the orch and the operator made, in time order with the reason for each choice, pruned by age. Never: audit log, history, journal.

Its `task` line becomes:
**task**: an entry a run works; only the operator makes or promotes one, or the orch under full autonomy from bug notes a `[dobby triage]` line from the dobby lists. Never: card, job.

`plugins/ly/skills/board-policy/SKILL.md`'s Tasks section names that exception and points to the orch's Full autonomy rules.

Rationale: two new terms, and D7 changes who may make a task.

### Added after Discussion (parent, 2026-12-02): F21: D6's held set closes the first-tick window and the outage gap, with a named gap bound

Decision: In D6: (1) the full-left time stored is the time of the last recorded tick that read the prime at `full`, set on the first tick that reads it below `full`, so a bug note created at or after that last full tick and before the full-since time is held; the notes filed between the last full tick and the dip's notice are held on purpose. (2) The gap rule runs on every tick that records, whatever the prime's level: when a tick comes more than the gap bound after the last recorded tick, every unseen bug note created since that tick goes into the held set, so a dobby restarted below `full` holds what was filed while it was down. (3) The gap bound is one named constant, twice dobbyengine's `idleCeiling`, in place of 'two tick intervals'. The D1-D6 acceptance bullet gains one row: a bug note under a beam at `full`, created while the dobby was down with the prime lowered to `true`, is held when the dobby restarts below `full` and the prime then returns to `full`.

Rationale: Round 3's F21 named the two remaining paths and the unnamed bound; its fix stays inside D6's held-set design and widens no scope. Recorded by the parent under full autonomy so the round can be accepted at the hard cap with the finding settled in the record.

### Added after Discussion (parent, 2026-12-02): F22: D9's replay losses are reported from a failed push and from the dobby's catch-up pull

Decision: In D9's replay-loss bullet: (1) fabric returns the replay's lost and refused changes from `Bolt.Push` and `Bolt.PushRecorded` together with the push's error, accumulated over every replay the push's retries ran, and `syncBoard` and `pushOwnerCommit` append their events before they return a failed push's error as well as after a clean push; the plan writer picks whether the outcome rides in the return types or in the `Mutations` record the callers already pass. (2) `pullBoltForCatchUp` in internal/battencli/catchup.go is a fourth appender beside `pullBolt`, appending under a fresh board lock with D8's bounded wait after its pull returns. The pulls and pushes outside these four only log.

Rationale: Round 3's F22 named the two replays with no appender; its fix adds one carrier and one appender inside D9's design and widens no scope. Recorded by the parent under full autonomy so the round can be accepted at the hard cap with the finding settled in the record.

### Added after Discussion (parent, 2026-12-03): Shared hub event kind names

Decision: hub-event-writers and hub-event-digest both add one identical const block of new kinds to internal/hubevents/event.go, directly after the block ending with KindReplayRefused: KindRunStart run-start, KindLanding landing, KindHalt halt, KindChase chase, KindSeverePost severe-post, KindIntakeStart intake-start, KindIntakeConclusion intake-conclusion, KindTriage triage, KindSettle settle (stop-settling verbs and shed driver settlements), KindConfigChange config-change, KindSlackPost slack-post. The exact block, byte for byte, is in /home/knatte/Code/loomyard-LYMHUB/loomyard/.scratch/hub-event-kinds.md. The writers write their events under these names; the digest keys on them as hub-event-digest proposed.

Rationale: The two tasks run in parallel off hub-event-record and both need the names now; an identical block in both lets either land first and the second merge cleanly, with no wait between them.

## Constraints

- A Bolt commit replays by entry only when a registered replayer claims every path in it (`internal/fabricengine/replay.go`), and every append commits the event file.
  So the event replayer is registered in every process that registers the board's, before any line is written.
  A build older than this change replays such a commit through the fallback it takes today for any unclaimed Bolt path.
- `report` is a hub-wide config module per `lym config --help`; `report.event_retention_days` lands with its default in `internal/reportconfig/template.yaml`, so no run writes hub-wide config.
  `beam.intake_interval_min` and `beam.triage_wait_h` land in `internal/dobbyengine/template.yaml`.
- Clocks of a hub's machines may differ; the record orders by each line's own time and does not correct skew.
- Event text, an intake close reason included, may quote an outsider's issue; the record and the digest are data for the operator, and no agent acts on them.
- `PATTERN-github-auth`: every GitHub read goes through githubclient, and only the intake verbs close an issue.

## Auto-mode assumptions

- Every default, placement and release rule in D3, D6, D7 and D8 is an auto-pick; the support log's Question ledger records each with its reason.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity LOW, open in rounds 1)
  - hubreconcile-local-override-files-not-snapshotted (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D2, D9: a tier1 CLI test with a built `lym` runs a board upsert with `why`, a config set and `lym loom decision add`,
  and reads one event each with actor and why, and with the entry for the upsert and the decision add;
  a run's row status write adds none.
  With an intake record naming a live strand, `lym board intake start` is refused naming the strand.
- D7: Review: `contracts/orchrole/role-autonomy.md`'s Full autonomy holds the triage rule as D7 states it, and asks for a why on every settling, board and config call (D9);
  its Severe halts class 2 sentence names the triage exception beside the merge task.
- D12: Review: `internal/heddleengine/glossary.md` holds the two new lines and the new `task` line, and `plugins/ly/skills/board-policy/SKILL.md` names the full-autonomy exception.
