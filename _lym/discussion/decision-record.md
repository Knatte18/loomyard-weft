## Goal

An intake agent started by lym board intake start, issue author trust, and a board guard and outsider mark for the intake strand

Takes: The hub's issues through internal/hubissues and githubclient's token; the board's write section and its task-creation check (internal/boardengine/taskguard.go, board.go); the board-tidy agent's start through shuttle (internal/dobbyengine/tidy.go, beamcli's runnerAgentShuttle) as the model for the intake agent's launch; the intake verbs in internal/boardcli/intake.go and internal/boardengine/intake.go.
Delivers: D1's reads, which D5's marks need: hubissues gains each issue's and comment's author login, the token's own login from GET /user through githubclient, and a trust verdict from a fresh read, an author that does not read making the issue untrusted; dobby-intake-triage lists D1 and builds its use in the dobby. D2 whole: internal/intakeagent with its record under the prime's .lym/beam/ named in internal/lymdirs and written under a lock (strand GUID, full agent name, start time, report path, starter, and the listing's issues with their untrusted flags), its start through shuttle as role intake with a 30-minute timeout extended by usage-limit waits and the nearest live orch as parent, its agentconfig role entry, its stencil under contracts/stencils/beam carrying the four outcomes, the refused-fold-imported-as-new-note rule and the done line, the conclude calls the dobby drives (stop the strand, read the report, clear the record), and lym board intake start over every open issue with its live-strand and owner-machine refusals; contracts/orchrole/role-intake.md keeps only the orch's part. D5 whole: the intake-strand guard in the write section beside checkTaskCreation, judging Config.StrandName against the record, with each refusal's way forward; list and import from the strand writing their verdicts into the record before any issue text prints or the board is written; GitHub reads before the write lock; the outsider_text field set by import, by intake-strand writes and by merge, no verb clearing it and no payload setting it, sticky in replayFields.
Exports: intakeagent's record read, its start taking an issue list and a starter, and its conclude call, which dobby-intake-triage drives; hubissues' trust verdict per issue, which the dobby's listing reads; the outsider_text field, which the dobby's triage reads.

## Scope

The part changes these packages:

- internal/hubissues (about 160 changed lines)
- internal/githubclient (about 50 changed lines)
- internal/intakeagent (about 450 changed lines)
- internal/boardcli (about 280 changed lines)
- internal/boardengine (about 380 changed lines)
- internal/agentconfig (about 20 changed lines)
- internal/lymdirs (about 5 changed lines)
- contracts/stencils/beam (about 90 changed lines)
- contracts/orchrole (about 40 changed lines)

## Decisions

### D2 — An intake agent and the verb that starts it

`internal/intakeagent` (new) starts one intake agent in its own window through shuttle, as the dobby's board-tidy agent starts (`internal/dobbyengine/tidy.go`):
role `intake`, a stencil of its own that renders the parent and edit directives, a report file, and a 30-minute timeout extended by usage-limit waits.
Its parent is the nearest live orch.
The role gets an `agentconfig` role entry, so every engine launches it with the same skills, guards and directives.

The package keeps one intake record under the prime's `.lym/beam/` directory, named through `internal/lymdirs/dirs.go`, written under a lock:
the strand GUID and full agent name, start time, report path, starter (`dobby` or the verb's caller),
and the issue numbers of the listing the agent works, each with whether any read during the strand's life saw an author other than the token's login (D5).

`lym board intake start` (new) starts the agent over every open issue.
It refuses while the record names a live strand, naming it, and refuses off the prime's owner machine, naming that machine and the prime's orch there as the way forward.
The dobby's start (D3) passes only trusted issues.

The stencil carries the outcome rules `contracts/orchrole/role-intake.md` now gives the orch's fork:
a new note, a fold into a note, a close as noise or a close as already fixed, with the same conditions and one report line per issue.
A fold the board refuses, because the entry is run-held or is a task, is imported as a new note instead.
It ends the report with a completion line `done` and sends no message; the dobby's `[dobby intake]` line (D4) is the one report the orch gets.
`role-intake.md` keeps only the orch's part: run `lym board intake start` on the operator's ask instead of a fork, and handle the `failed` lines of the `[dobby intake]` line.

Rationale: the operator ruled that a verb opens the intake agent in its own window as board-tidy does;
one agent for both starters keeps the intake rules in one place.

### D5 — The board guard bounds the intake strand, and outsider text is marked

From a strand of role `intake` the board refuses every write unless the intake record names that strand:
the guard compares `Config.StrandName` with the full agent name the record holds (D2),
and counts the record as naming the strand while the record exists, the dobby clearing it at conclusion (D4).
The refusal names the strand's end as the way forward, so a strand that outlives its record writes nothing.
From a strand the record names, only these net changes pass, judged in the write section beside the task-creation check (`internal/boardengine/taskguard.go`):

- an upsert of a new note whose `issues` names an issue of the record's listing;
- an upsert that only adds module labels to an existing note;
- `lym board intake import` of an issue in the listing, as a new note or a fold into a note.

Every other change from that strand is refused:
a task creation, promotion, release, status change, removal, merge, `run_settings` write, a fold into a task, and an added type label such as `bug` among them.
A creation, promotion or type-label refusal names a new note (`"kind":"note"`) as the way forward;
a refused fold names `lym board intake import` of the issue as a new note, which closes the issue as a fold would;
any other refusal names the four outcomes D2 gives the agent.
`lym board intake list` from that strand prints only the record's listing, and `import` or `close` of an issue outside it is refused naming the listing.

Entries gain a board field `outsider_text`, which no verb clears and no upsert payload sets.
It is set when the text is written:

- `lym board intake import`, by any caller, sets it on the entry it creates or folds into when the issue is untrusted,
  judged from the same read that fetched the text it writes, never a second read;
- every note an intake strand creates, folds into or relabels gets it when the intake record holds any issue a read saw untrusted at write time;
- `lym board merge` sets it on the kept entry when any merged entry carries it.

Each read the strand makes writes its verdicts into the intake record: the start's listing, every `lym board intake list` from the strand, and every import.
An issue a read saw untrusted stays so in the record.
A read from an intake strand, `lym board intake list` and `lym board intake import` alike,
writes its verdicts into the intake record before it prints any issue text or writes the board;
a read whose verdict write fails prints no issue text and writes nothing.
Its refusal names the strand's end as the way forward when the record no longer names the strand, and a retry otherwise.
Every GitHub read runs before the write section takes the board's write lock and passes its verdict in,
so no board write waits on GitHub under the lock.
A trust read that fails refuses the write, naming a retry, so no unmarked text lands on a failed read.
The board replayer's field table merges the field as sticky: a side that set it wins.

Bound: the guard trusts the strand name its caller passes, as `boardengine.IsRunAgentSession` does,
so it bounds an agent steered through lym's verbs, not a process that forges its name.
A label-only upsert adds no type label, so the strand cannot steer an existing note into triage.
A marked note never enters automatic triage (D6, D7); the operator promotes it by hand once vetted.

Rationale: the intake strand's name carries no slug, so the run-agent check would let it create or release a task.
The agent's context holds the text of every issue the strand read, whichever issue a note names,
so the mark is judged per strand from every read it made, and a strand whose reads all stay trusted, as a dobby start's do, marks nothing.

### Added after Discussion (parent, 2026-12-02): F21: D6's held set closes the first-tick window and the outage gap, with a named gap bound

Decision: In D6: (1) the full-left time stored is the time of the last recorded tick that read the prime at `full`, set on the first tick that reads it below `full`, so a bug note created at or after that last full tick and before the full-since time is held; the notes filed between the last full tick and the dip's notice are held on purpose. (2) The gap rule runs on every tick that records, whatever the prime's level: when a tick comes more than the gap bound after the last recorded tick, every unseen bug note created since that tick goes into the held set, so a dobby restarted below `full` holds what was filed while it was down. (3) The gap bound is one named constant, twice dobbyengine's `idleCeiling`, in place of 'two tick intervals'. The D1-D6 acceptance bullet gains one row: a bug note under a beam at `full`, created while the dobby was down with the prime lowered to `true`, is held when the dobby restarts below `full` and the prime then returns to `full`.

Rationale: Round 3's F21 named the two remaining paths and the unnamed bound; its fix stays inside D6's held-set design and widens no scope. Recorded by the parent under full autonomy so the round can be accepted at the hard cap with the finding settled in the record.

### Added after Discussion (parent, 2026-12-02): F22: D9's replay losses are reported from a failed push and from the dobby's catch-up pull

Decision: In D9's replay-loss bullet: (1) fabric returns the replay's lost and refused changes from `Bolt.Push` and `Bolt.PushRecorded` together with the push's error, accumulated over every replay the push's retries ran, and `syncBoard` and `pushOwnerCommit` append their events before they return a failed push's error as well as after a clean push; the plan writer picks whether the outcome rides in the return types or in the `Mutations` record the callers already pass. (2) `pullBoltForCatchUp` in internal/battencli/catchup.go is a fourth appender beside `pullBolt`, appending under a fresh board lock with D8's bounded wait after its pull returns. The pulls and pushes outside these four only log.

Rationale: Round 3's F22 named the two replays with no appender; its fix adds one carrier and one appender inside D9's design and widens no scope. Recorded by the parent under full autonomy so the round can be accepted at the hard cap with the finding settled in the record.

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
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity BLOCKING, open in rounds 2)
  - handwritten-github-answers (class decision, severity BLOCKING, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D5: a tier0 boardengine test writes from an `intake` strand.
  - A new note naming a listed issue and a module label add pass.
  - A task creation, a release, a merge, a fold into a task, a type label add, an import outside the listing, and any write once the record no longer names the strand are refused, each naming its way forward.
  - An import of an issue whose outsider comment arrived after the listing marks the note, and a merge carries the mark to the kept entry.
  - A strand over a mixed listing writes a note naming only the trusted issue, and the note is marked.
  - In a tier0 boardcli test, a `lym board intake list --full` from a strand whose intake record cannot be written prints no issue text.
  - A replay of a local commit that set the mark onto a moved origin keeps it.
- D2: Review: `contracts/orchrole/role-intake.md` keeps only the orch's part, and the intake stencil carries the four outcomes and the `done` line.
