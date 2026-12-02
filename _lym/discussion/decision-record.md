## Goal

Under full autonomy the dobby starts intake on a timer, concludes the intake agent, and lists bug notes to the orch for triage

Takes: intake-agent-guard's intakeagent record, start and conclude calls, hubissues' trust verdict and the outsider_text field; dobbyengine.LookupAutonomy (internal/dobbyengine/tasksetting.go); the dobby's state record (internal/dobbyengine/state.go), tick and idleCeiling (internal/dobbyengine/loop.go) and the probe interval as project-lanes leaves them; the hub settings table (boardView.hubSettingsTable in internal/boardengine/beammodes.go).
Delivers: D1's use in the dobby: a fresh trust read per listing, and the agent started over the trusted issues alone (intake-agent-guard builds D1's reads). D3 whole: beam.intake_interval_min in internal/dobbyengine/template.yaml, default 60, below 5 refused at load as beam.halt_chase_min is; one listing per interval in the prime's dobby on the owner machine under full; the last listing's time and the failed issue numbers in the state record. D4 whole: conclusion at every level on a done report, an ended strand or a passed deadline, the [dobby intake] line to the nearest live orch before the record clears. D6 whole with F21: beam.triage_wait_h, default 24, at least 1; the seen and held sets, the triage stamp, each tick's start, end, bug notes and prime level; the full-since and full-left times; the gap rule on every recording tick with the gap bound as one named constant, twice the longer of idleCeiling and the probe interval; the [dobby triage] line with new and due marks, a note entering the seen set only once the post succeeds. D11 whole: the README hub settings row with both keys as the prime resolves them and whether automatic intake runs.
Exports: the dobby's intake start, intake conclusion and triage-line sites, where hub-event-writers writes their events.

## Scope

The part changes these packages:

- internal/dobbyengine (about 950 changed lines)
- internal/beamcli (about 150 changed lines)
- internal/boardengine (about 60 changed lines)
- internal/hubgeom (about 30 changed lines)

## Decisions

### D1 — Trusted issues are written wholly by the token's login

`internal/hubissues/hubissues.go` gains the author login of each issue and each comment,
which GitHub's REST issue and issue-comment objects carry as `user.login` (docs.github.com, REST API, Issues and Issue comments),
and the login of the token githubclient resolves, from `GET /user` (docs.github.com, REST API, Users, "Get the authenticated user").
An issue is trusted when its author and the author of every comment on it is that login.
An author that does not read, such as a deleted user, makes the issue untrusted.
A trusted verdict comes from a fresh read each time code needs it and is never carried from an earlier listing;
an untrusted verdict is carried for the life of an intake strand (D5).

`lym selfreport create` files through githubclient's token (`internal/selfreportengine/selfreport.go`), and this hub's origin is the selfreport target repository,
so the operator's own issues and selfreport's are both trusted.

Bound: an author login says who filed the text, not who edited it last; a collaborator with write access who edits a trusted issue's body is trusted as the repository's own.

Rationale: the entry proposes taking automatically only the operator's issues and selfreport's;
both share the token's login, so one login comparison covers both, and no text an outsider wrote reaches an automatic intake.

### D3 — The dobby's intake timer under full

The prime's dobby, on the prime's owner machine only and only while the prime's resolved `beam.autonomy` is `full`,
lists open issues through `hubissues` once per `beam.intake_interval_min` (new key, default 60).
The key is read from the prime's resolved config, and a value below 5 is refused at load, as `beam.halt_chase_min` below 1 is.
The dobby keeps the time of its last listing in its state record (`internal/dobbyengine/state.go`), so a re-exec inside the interval lists nothing.

A listing that holds a trusted issue (D1) starts the agent over the trusted issues alone; untrusted issues stay open for the operator.
An empty trusted listing, a listing error or an agent in flight starts nothing; an error is logged and retried at the next interval.
The state record keeps the issue numbers an earlier agent reported `failed`;
those are left out of the dobby's listing until a listing no longer shows them open.

Bound: one listing per interval and one intake agent at a time, both only in the prime's dobby on the owner machine under `full`;
the listing makes no model call, so the agent spawns only when there is trusted work.

Rationale: the operator set dobby-started intake every N minutes under `full`, listing first at no model cost, with 60 minutes proposed.

### D4 — The dobby concludes the intake agent

At every autonomy level, the prime's dobby concludes the agent the intake record names once its report ends with `done`, its strand has ended, or its deadline has passed:
it stops the strand through shuttle's stop verb, records the `failed` issue numbers (D3), clears the record,
and posts one `[dobby intake]` line to the nearest live orch naming the notes filed, the entries folded into, the issues closed and each `failed` line.
A report without `done` counts as no report, and the line then names the agent's start time and `lym board intake start`.
The notice goes out before the record is cleared, so a failed notice is retried on the next tick.

Rationale: a re-exec'd dobby concludes an agent an earlier process or the verb started, the same way board-tidy is concluded.

### D6 — The dobby's triage line

Triage runs only in the prime's dobby on the prime's owner machine, only while the prime's resolved `beam.autonomy` is `full`.
A bug note is an entry of kind note labelled `bug`, not a Sketch, not marked `outsider_text`,
whose `beam.autonomy` resolves to `full` through `dobbyengine.LookupAutonomy` over its board chain.

The dobby keeps in its state record a seen set of bug notes, apart from it a held set,
a stamp written when it first runs triage, and, recorded on every tick at every level,
the tick's start time, the time it ended, the bug notes the board held and the prime's resolved `beam.autonomy`.
On the first tick that reads the prime below `full` after a recorded tick at `full`,
the dobby stores as the full-left time the time of the last recorded tick that read the prime at `full`.
On the first tick at which it reads the prime at `full` after a recorded tick at a lower level, or with no recorded level,
it stores that tick's time as the full-since time.
A dobby whose state record holds no triage stamp, on a first run or on a machine that has just become the prime's owner,
puts every bug note the board then holds in the held set.

Every tick that records, at every level, runs the gap rule before it records:
when the tick starts more than the gap bound after the last recorded tick ended,
as after the dobby was down or the machine slept,
it puts in the held set every unseen bug note created since that recorded tick ended.
So a dobby restarted below `full` holds what was filed while it was down.
The gap bound is twice the longer of two waits:
`idleCeiling` (`internal/dobbyengine/loop.go`) and the probe interval, batten's `notice_probe_s`.
The loop waits the probe interval while a run is in flight,
and while idle a wait that doubles up to `idleCeiling` and is never shorter than the probe interval.
The gap runs from a tick's end, so a slow tick under `full` holds nothing filed while it ran.

On a triage tick it also puts in the held set:

- every unseen bug note created before the full-since time and, when a full-left time is stored, at or after it;
- every unseen bug note created before the last tick that was no bug note on it.

A note filed after the last tick at `full` and before the tick that notices the dip is held on purpose,
since the dobby cannot tell whether the prime still stood at `full` when it was filed.
So notes filed while the prime or their own chain was below `full`, or while no dobby ran, never come due at once,
and a note filed under `full` before the prime dipped below it is listed once the prime is back.
A held note is never listed and never comes due: it stays the operator's.

The dobby posts one `[dobby triage]` line, carrying `autonomy: full`, to the nearest live orch:

- after it concludes an intake agent, or after an interval's listing that started no agent, when an unseen bug note exists;
- on a probe tick, when a bug note has waited `beam.triage_wait_h` (new key, default 24, at least 1) since its creation and no line has listed it as due.

The line lists every bug note outside the held set with its handle, slug, module labels and age, each marked `new` or `due` where it is.
A note enters the seen set, or is recorded as listed due, only once the post succeeds.

Bound: at most one line per intake interval plus one per note that comes due; the dobby writes nothing to the board.

Rationale: the operator ruled that triage follows an intake that filed bug notes, and that a lone note waits until it can be bundled or has waited about a day;
listing every bug note lets the orch bundle a new note with older ones of the same package, and the held set keeps a backlog from turning into tasks when `full` is switched on.

### D11 — The board shows the intake interval and triage wait

The board README's hub settings table (`internal/boardengine/beammodes.go`) gains a row naming `beam.intake_interval_min` and `beam.triage_wait_h` as the prime resolves them,
and whether automatic intake runs: on under `full`, otherwise on the operator's word.

Rationale: the operator asked for the interval to be shown on the board.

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
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity BLOCKING, open in rounds 1)
  - F2 (class consistency, severity BLOCKING, open in rounds 1)
  - backticked-outcome-words-unread (class design, severity MEDIUM, open in rounds 1)
  - chain-below-hold-at-every-level (class scope, severity MEDIUM, open in rounds 1)
  - failed-post-untested (class design, severity MEDIUM, open in rounds 1)
  - gap-rule-not-isolated-by-test (class design, severity MEDIUM, open in rounds 1)
  - intake-tests-stand-in-for-modules (class decision, severity BLOCKING, open in rounds 1)
  - last-tick-end-set-mid-tick (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1, D2, D3, D4, D6: a tier0 dobby test with a stand-in shuttle and recorded GitHub answers runs under `full` on a listing holding one trusted and one outsider-commented issue.
  It checks:
  - the agent starts over the trusted issue alone, and no second agent starts inside the interval;
  - a report ending `done` yields one `[dobby intake]` line and a `[dobby triage]` line listing the new bug note;
  - a held note, a marked note and a note below `full` are not listed, and a held note never comes due;
  - a bug note under a beam at `full`, created while the prime sat at `true`, is held when the prime switches to `full`,
  and an unlisted bug note filed under `full` before a dip of the prime to `true` is listed once the prime is back at `full`;
  - a bug note under a beam at `full`, created while the dobby was down with the prime lowered to `true`,
  is held when the dobby restarts below `full` and the prime then returns to `full`;
  - a note past `beam.triage_wait_h` is listed due once;
  - under `true` no listing or triage runs, yet a verb-started agent is concluded.
- D11: the board README render test shows the intake row under `full` and under `true`.
