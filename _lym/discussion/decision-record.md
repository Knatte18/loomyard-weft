# Decision record — intake-under-full-autonomy

## Goal

Two parts, designed together because the second records what the first does.

1. Under `beam.autonomy: full`, the prime's dobby takes in the hub's open GitHub issues on a timer through an intake agent,
   and the orch triages bug notes into bundled darn tasks, so overnight work goes on with no operator step.
2. One rolling event record per hub holds every event in time order, with actor, entry and reason,
   and `lym report digest --since <time>` renders a span of it as a short summary,
   so an operator back after about 8 hours sees what was done, chosen and processed without reading git history.

## Scope

In scope:

- Author reads in `internal/hubissues/hubissues.go`, and the token's own login.
- A dobby-or-verb-started intake agent (`internal/intakeagent` (new)) and `lym board intake start` (new).
- The dobby's intake timer and its triage line under `full`.
- The orch's triage rules under `full` in `contracts/orchrole/role-autonomy.md`.
- A board guard for the intake strand, and an outsider-text mark on board entries.
- The hub event record (`internal/hubevents` (new)), its writers at the existing choke points, its Bolt replayer, its pruning, and `lym report digest`.
- The intake interval and triage wait row on the board README's hub settings table.
- Glossary, orch role text and `ly:board-policy` wording for the above.

Out of scope:

- Automatic intake or triage below `full`; under `false` and `true` intake runs only on the operator's word, as today.
- Triage of notes that are not bug notes: enhancement, feature and research notes, Sketches and projects.
- Any change to how runs, halts or settlements behave; the record only records them.
- Slack: no new Slack post; the event record is where triage and intake outcomes are read.

## Decisions

### D1 — Trusted issues are written wholly by the token's login

`internal/hubissues/hubissues.go` gains the author login of each issue and each comment,
which GitHub's REST issue and issue-comment objects carry as `user.login` (docs.github.com, REST API, Issues and Issue comments),
and the login of the token githubclient resolves, from `GET /user` (docs.github.com, REST API, Users, "Get the authenticated user").
An issue is trusted when its author and the author of every comment on it is that login.
An author that does not read, such as a deleted user, makes the issue untrusted.
Trust is judged from a fresh read each time code needs it, never carried from an earlier listing.

`lym selfreport create` files through githubclient's token (`internal/selfreportengine/selfreport.go`), and this hub's origin is the selfreport target repository,
so the operator's own issues and selfreport's are both trusted.

Bound: an author login says who filed the text, not who edited it last; a collaborator with write access who edits a trusted issue's body is trusted as the repository's own.

Rationale: the entry proposes taking automatically only the operator's issues and selfreport's;
both share the token's login, so one login comparison covers both, and no text an outsider wrote reaches an automatic intake.

### D2 — An intake agent and the verb that starts it

`internal/intakeagent` (new) starts one intake agent in its own window through shuttle, as the dobby's board-tidy agent starts (`internal/dobbyengine/tidy.go`):
role `intake`, a stencil of its own that renders the parent and edit directives, a report file, and a 30-minute timeout extended by usage-limit waits.
Its parent is the nearest live orch.
The role gets an `agentconfig` role entry, so every engine launches it with the same skills, guards and directives.

The package keeps one intake record under the prime's `.lym/beam/` directory, named through `internal/lymdirs/dirs.go`, written under a lock:
the strand GUID, start time, report path, starter (`dobby` or the verb's caller), and the issue numbers of the listing the agent works.

`lym board intake start` (new) starts the agent over every open issue.
It refuses while the record names a live strand, naming it, and refuses off the prime's owner machine, naming that machine and the prime's orch there as the way forward.
The dobby's start (D3) passes only trusted issues.

The stencil carries the outcome rules `contracts/orchrole/role-intake.md` now gives the orch's fork:
a new note, a fold into a note, a close as noise or a close as already fixed, with the same conditions and one report line per issue.
It ends the report with a completion line `done` and sends no message; the dobby's `[dobby intake]` line (D4) is the one report the orch gets.
`role-intake.md` keeps only the orch's part: run `lym board intake start` on the operator's ask instead of a fork, and handle the `failed` lines of the `[dobby intake]` line.

Rationale: the operator ruled that a verb opens the intake agent in its own window as board-tidy does;
one agent for both starters keeps the intake rules in one place.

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

### D5 — The board guard bounds the intake strand, and outsider text is marked

From a strand of role `intake` the board refuses every write unless the intake record names that strand as live;
the refusal names the strand's end as the way forward, so a strand that outlives its record writes nothing.
From a strand the record names, only these net changes pass, judged in the write section beside the task-creation check (`internal/boardengine/taskguard.go`):

- an upsert of a new note whose `issues` names an issue of the record's listing;
- an upsert that only adds labels to an existing note;
- `lym board intake import` of an issue in the listing, as a new note or a fold into a note.

Every other change from that strand is refused, a task creation, promotion, release, status change, removal, merge and `run_settings` write among them.
A creation or promotion refusal names `"kind":"note"` as the way forward; any other refusal names leaving the change to the agent's parent through creel.
`lym board intake list` from that strand prints only the record's listing, and `import` or `close` of an issue outside it is refused naming the listing.

Entries gain a board field `outsider_text`, which no verb clears and no upsert payload sets.
It is set when the text is written, from a fresh trust read (D1):

- `lym board intake import`, by any caller, sets it on the entry it creates or folds into when the issue is untrusted;
- an intake-strand upsert of a new note sets it when an issue its `issues` names is untrusted;
- `lym board merge` sets it on the kept entry when any merged entry carries it.

The board replayer's field table merges it as sticky: a side that set it wins.
A trust read that fails refuses the write, naming a retry, so no unmarked text lands on a failed read.

Bound: the guard trusts the strand name its caller passes, as `boardengine.IsRunAgentSession` does,
so it bounds an agent steered through lym's verbs, not a process that forges its name.
A marked note never enters automatic triage (D6, D7); the operator promotes it by hand once vetted.

Rationale: the intake strand's name carries no slug, so the run-agent check would let it create or release a task;
the operator's own intake takes untrusted issues, and a comment can arrive after a trusted listing, so the mark is judged when the text is written.
A mark written with the text outlives a comment its author later deletes.

### D6 — The dobby's triage line

Triage runs only in the prime's dobby on the prime's owner machine, only while the prime's resolved `beam.autonomy` is `full`.
A bug note is an entry of kind note labelled `bug`, not a Sketch, not marked `outsider_text`,
whose `beam.autonomy` resolves to `full` through `dobbyengine.LookupAutonomy` over its board chain.

The dobby keeps in its state record a seen set of bug notes and, apart from it, a held set.
A dobby with no seen set, on a first run or on a machine that has just become the prime's owner, puts every bug note the board then holds in the held set.
A held note is never listed and never comes due: it stays the operator's.

The dobby posts one `[dobby triage]` line, carrying `autonomy: full`, to the nearest live orch:

- after it concludes an intake agent, or after an interval's listing that started no agent, when an unseen bug note exists;
- on a probe tick, when a bug note has waited `beam.triage_wait_h` (new key, default 24, at least 1) since its creation and no line has listed it as due.

The line lists every bug note outside the held set with its handle, slug, module labels and age, each marked `new` or `due` where it is.
A note enters the seen set, or is recorded as listed due, only once the post succeeds.

Bound: at most one line per intake interval plus one per note that comes due; the dobby writes nothing to the board.

Rationale: the operator ruled that triage follows an intake that filed bug notes, and that a lone note waits until it can be bundled or has waited about a day;
listing every bug note lets the orch bundle a new note with older ones of the same package, and the held set keeps a backlog from turning into tasks when `full` is switched on.

### D7 — Under full the orch bundles bug notes into darn tasks and releases them

`contracts/orchrole/role-autonomy.md`'s Full autonomy gains a triage rule for a `[dobby triage]` line, which the orch settles itself:

- It reads each listed note with `lym board get` first and skips one that is no longer a bug note or now carries `outsider_text`.
- It puts each note in one group: the package its fix touches, read from its module labels and body; a note joins one group only.
- A group of two or more notes, or one holding a `due` note, becomes one task: the orch keeps one note, folds the others into it with `lym board merge`, and promotes the kept note.
  Any other note waits for a later line.
- The task's recipe is `darn` and its profile `light` for one note, `solid` for a bundle, as `ly:board-policy` picks profiles.
- Its `depends_on` names each running or released task carrying one of its module labels.
- It stays in the project of the kept note, or the project the hub's board rules name for bundled fixes.
- The orch then releases it.
- Every write carries a `why` (D9) naming the notes bundled and the rule that made the task.
- A note whose fix needs more than darn light or solid, such as a feature, a scope change or a wide change, stays a note.
- It never makes a motif task, a project or a raddle split from triage, never sets profile `wide`, and never takes a note the line does not list.

Bound: the rule lets the orch make and release tasks only from bug notes a `[dobby triage]` line lists, only as darn light or solid, and only under `full`.
It is held by the role text and review: the board's task guard admits the orch, as it does for the operator's asks today,
and the event record shows every task the orch made with its why.

Rationale: the entry leaves open whether bundles wait as drafts; under `full` the operator is away by design,
so drafts would stall every fix until morning, while darn on listed bug notes bounds what autonomy starts.
The operator asked for bundles over many small tasks, and the board policy runs a bundle as `solid`.

### D8 — One event record per hub, in Bolt

`internal/hubevents` (new) owns the hub's event record: one JSON-lines file under Bolt's `_lym` directory, named through `internal/lymdirs/dirs.go`.
Each line holds the time in UTC, a unique id, the machine, the actor, the entry's handle and slug when there is one, the event kind, what was done, and why.
The actor is the strand name, a lym program such as `<shortname>:DOBBY`, or `operator` for a call with no strand.
Reads keep unknown keys.

An append holds the board's write lock, the lock under which `commitDirty` in `internal/boardengine/sync.go` stages and commits Bolt's whole working tree.
A caller that already holds it, the board's write section, appends under the lock it holds; every other caller takes it.
The line's time is stamped under the lock, so a machine's lines stand in time order.
The append then starts the Bolt pusher board writes start, so the line reaches origin within the pusher's interval and no verb waits for git.
An append that finds a line a day past `report.event_retention_days` (new key, hub-wide, default 14, at least 1) drops every line past the bound in the same write.
A failed append, such as a missing Bolt or a lock timeout, is logged and never fails the verb that made the event.

A Bolt replayer (`fabricengine.BoltReplayer`), registered wherever the board's replayer is, as heddle's is (`internal/heddleengine/replayer.go`),
merges a diverged commit by line id: origin's lines, plus the commit's added lines, less the lines the commit pruned, ordered by time then id.

Bound: the record holds what lym's verbs and programs report; a write made outside lym, such as a hand edit of `board.json`, makes no line.

Rationale: the operator ruled one file per hub, updated as events happen, pruned by age;
Bolt is the one place every machine of the hub sees, and the by-line replay keeps two machines' appends from conflicting.

### D9 — Each event is written at its choke point, with a why

These write one event each, through `hubevents`:

- Every committed board write in the board's write section, from any verb, with its actor and net change:
  creations, promotions, releases, merges, removals, dependency, status, recipe, profile and `run_settings` changes, and intake imports with their outcome.
  A run's row-by-row status write is no event; its start, landing and halts are (below).
  A local board change the board's replay reports lost or refused writes an event naming the loss.
- Each config change, with the key, the old and new value, the layer and the actor:
  `configengine.Set` and `configengine.Unset`, and the `lym config` editor's save, one event per changed key.
  A program's rewrite, such as the dobby's reinterpretation or hubreconcile's walk, names that program as its actor.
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

### D10 — lym report digest

`lym report digest --since <time>` (new), registered in `internal/reportcli/cli.go`, reads the event record and the board and prints a short summary for the span:
grouped by entry, what landed, what runs or stands halted and at which row, what was chosen and why, and what waits for the operator:
held runs, severe halts, merge-ready beams and split approvals from the span's Slack posts that are still open on the board.
`--since` takes an RFC 3339 time or a duration back from now, such as `8h`; it defaults to `12h`.
Events with no entry, such as config changes, form a group of their own.
A span older than the retention bound prints what the record still holds and says where it starts.

Rationale: the operator reads one short summary on return; grouping by entry beats a time-ordered dump.

### D11 — The board shows the intake interval and triage wait

The board README's hub settings table (`internal/boardengine/beammodes.go`) gains a row naming `beam.intake_interval_min` and `beam.triage_wait_h` as the prime resolves them,
and whether automatic intake runs: on under `full`, otherwise on the operator's word.

Rationale: the operator asked for the interval to be shown on the board.

### D12 — The glossary and board policy name the new terms

`internal/heddleengine/glossary.md` gains:

- **intake agent**: the agent the dobby under full autonomy, or `lym board intake start` on the operator's word, opens to take the hub repository's open issues onto the board as notes or folds, or close them. Never: intake fork.
- **event record**: the hub's one rolling record, in Bolt, of every event lym, the orch and the operator made, in time order with the reason for each choice, pruned by age. Never: audit log, history, journal.

Its `task` line becomes:
**task**: an entry a run works; only the operator makes or promotes one, or the orch under full autonomy from bug notes a `[dobby triage]` line lists. Never: card, job.

`plugins/ly/skills/board-policy/SKILL.md`'s Tasks section names that exception and points to the orch's Full autonomy rules.

Rationale: two new terms, and D7 changes who may make a task.

## Constraints

- A Bolt commit replays by entry only when a registered replayer claims every path in it (`internal/fabricengine/replay.go`), and `commitDirty` puts the event file in nearly every board commit.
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

None.

## Acceptance criteria

- D1, D2, D3, D4, D6: a tier0 dobby test with a stand-in shuttle and recorded GitHub answers runs under `full` on a listing holding one trusted and one outsider-commented issue.
  It checks:
  - the agent starts over the trusted issue alone, and no second agent starts inside the interval;
  - a report ending `done` yields one `[dobby intake]` line and a `[dobby triage]` line listing the new bug note;
  - a held note, a marked note and a note below `full` are not listed, and a held note never comes due;
  - a note past `beam.triage_wait_h` is listed due once;
  - under `true` no listing or triage runs, yet a verb-started agent is concluded.
- D2: a tier1 CLI test runs `lym board intake start` against a live intake record and sees the refusal naming the strand.
- D5: a tier0 boardengine test writes from an `intake` strand.
  - A new note naming a listed issue and a label add pass.
  - A task creation, a release, a merge, a fold into a task, an import outside the listing, and any write once the record no longer names the strand are refused, each naming its way forward.
  - An import of an issue whose outsider comment arrived after the listing marks the note, and a merge carries the mark to the kept entry.
  - A replay of a local commit that set the mark onto a moved origin keeps it.
- D8: a tier0 hubevents test appends from two writers, one of them holding the board's write lock, prunes lines past the bound, keeps an unknown key,
  and replays a diverged commit onto origin's file by line id in time order.
- D9: a tier1 CLI test with a built `lym` runs a board upsert with `why`, a config set and `lym loom decision add`, and reads one event each with actor, entry and why;
  a run's row status write adds none.
- D10: a tier0 reportengine test renders a digest from a fixture record and board, grouped by entry, with landed, halted, chosen-and-why and waiting-for-operator parts, and the note when the span predates the record.
- D11: the board README render test shows the intake row under `full` and under `true`.
- D7: Review: `contracts/orchrole/role-autonomy.md`'s Full autonomy holds the triage rule as D7 states it, and asks for a why on every settling, board and config call (D9).
- D2: Review: `contracts/orchrole/role-intake.md` keeps only the orch's part, and the intake stencil carries the four outcomes and the `done` line.
- D12: Review: `internal/heddleengine/glossary.md` holds the two new lines and the new `task` line, and `plugins/ly/skills/board-policy/SKILL.md` names the full-autonomy exception.
- Review: `PATTERN.md` holds the `PATTERN-hub-events` line below.

## PATTERN changes

- `PATTERN-hub-events` — adds: Recording a hub event: only via `internal/hubevents` (new), into its one Bolt file under the board's write lock, from each verb's choke point and dobby; a failed write never fails its verb; lines merge by id on replay and drop past `report.event_retention_days`.

## Notes for the plan writer

- The event file's format joins `PATTERN-sole-parsers`' background list, with `hubevents` as its sole parser.
- `hubevents` takes the Bolt directory as an absolute path from its callers, per `PATTERN-cwd-resolution`.
