## Goal

Autonomy module core: dispatch, run-post reroute, mail to the orch and reply relay

Takes: The Sketch's D1 to D4. Builds D1 whole: the module run once a tick by every dobby, its item kinds and dispatch asking stopclass.Decide per item at the level read when it takes the item, the lym-settle hub events, and the hand-off of every dobby Post seam to the orch (RunNoticeDeps.Post, KnockOffDeps.Orch, TriageDeps.Post, IntakeDeps.Post, GateHoldDeps.Post, ReportDeps.Post, RunWatchDeps.Post, landing, piecer and triage-agent lines) with ErrNoOrchStrand kept. Builds D2 whole, D3 whole (the autonomy-route row, the orchroute rule over Asker, FromPair, From and Destination, PostTags.Run on every orchcli notice path for a run including NotifyAsker's and NotifyFrom's callers in burlercli, loomcli, webstercli, reedcli and adoptcli and beamcli's two empty-tag NotifyRunFrom sites, creel's program-held open question, program settle-unanswered verb, hold mark and Fallback sweep) and D4 whole (the forward file with its instruction stencil per item kind and verdict under contracts/stencils/autonomy, the quoted original, and the relay record through internal/state). Executors for D6, D8, D10 and D11 are not built here: their items reach the orch through D4 under the rows as they read today. Plan note: orchroute already imports hubgeom, which imports dobbyengine, and creelcli imports orchroute, so StaleAfter and the tick-record reader must sit where orchroute can import them without reaching creelcli; the plan fixes that seat.
Delivers: Every level-dependent line for a run reaches the orch only through the module's one-line [autonomy] mail naming a file, at halts and full; the orch's reply reaches the asker as the module's reply; a dead, stale or stuck module falls back to the orch as at off through creel's Fallback sweep.
Exports: autonomyengine's module and its tick (production caller: beamcli's dobby wiring, in this part); autonomyengine.StaleAfter and the tick record (read by orchroute's rule, in this part); PostTags.Fallback (set by orchroute, read by creel's sweep, in this part); creel's program settle-unanswered and hold-mark verbs and GoClient.Reply (called by the module, in this part); stopclass's autonomy-route row (asked by orchroute, in this part)

## Scope

The part changes these packages:

- internal/autonomyengine (about 1500 changed lines)
- internal/creelengine (about 700 changed lines)
- internal/creelcli (about 180 changed lines)
- internal/orchroute (about 300 changed lines)
- internal/orchcli (about 60 changed lines)
- internal/burlercli (about 10 changed lines)
- internal/loomcli (about 10 changed lines)
- internal/webstercli (about 10 changed lines)
- internal/reedcli (about 10 changed lines)
- internal/adoptcli (about 15 changed lines)
- internal/dobbyengine (about 250 changed lines)
- internal/beamcli (about 250 changed lines)
- internal/stopclass (about 40 changed lines)
- docs (about 5 changed lines)
- contracts/stencils (about 30 changed lines)
- contracts/stencils/autonomy (about 250 changed lines)

## Decisions

### D1 — The autonomy module is a package of its own, run by every dobby

`internal/autonomyengine` (new) is the autonomy module.
Every dobby runs it once a tick, the prime's and each beam's, for the runs and the board entries under its own worktree.
It reads what it needs itself: its creel mailbox, the board, the runs' status and records, and the level through the dobby's per-task lookup.

Its items come from two places:

- its creel mailbox, which holds the run posts D3 routes to it;
- the dobby's own lines to the orch, handed to it in process.
  These are run notices, chase lines, `[dobby triage]` and `[dobby intake]` lines, the piecer's and the triage agent's hand-ons and settles, `[dobby report]` batches, `[beam drained]` and landing lines.
  Each Post seam the dobby has to the orch hands its line to the module instead of posting it.
  The Orch and `RunNotices.Post` seams still return `ErrNoOrchStrand` when the orch the module would mail has no recorded strand,
  so the knock-off (`internal/dobbyengine/knockoff.go`) and the piecer's hand-on read the same outcome as today.

For each item it asks `stopclass.Decide` for the item's row at the item's level.
It then takes one of three dispositions:

- `lym`: it acts itself through lym's verbs or Go seams.
  A disposition whose executor already lives in `internal/dobbyengine`, such as the piecer, the triage agent or the knock-off post, is reached through a seam.
- `lym` with a cold agent: it starts the agent through `shuttleengine` with its stencil, and settles its verdict file.
- `orch`, `operator` or `held`: it mails the orch, as D4 says.

An item no row covers, such as a plain report or a status line, goes to the orch through D4 with an instruction that it is for information.
Every action it takes records a `lym-settle` hub event naming the autonomy module as actor, with its why, through `internal/hubevents`.

Rationale: the operator asked for a Go module of its own that the dobby drives.
Reading the level per item, rather than once at the orch's start, ends the orch's dependence on when it started.
The existing cold agents already ask the table, so moving them changes no behaviour and only adds risk.

### D2 — The module's sender and mailbox

The module signs as a creel program.
The prime's dobby signs as `<shortname>:AUTONOMY`, and a beam's dobby as `<shortname>:<slug>:AUTONOMY`.
Both names are built with `agentname.FormatProgram` and `agentname.FormatScopedProgram` from one named constant in the module.
Each dobby reads its program's mailbox at its start, and then once every tick.
Creel takes a program as a receiver once it has read once.

Rationale: a program sender is lym's own.
The parent directive already has every agent act on lym's programs, so no trust rule is new.
A scoped name per beam keeps a beam's runs with that beam's dobby.

### D3 — A run's posts to an orch parent go to the module of the run's own dobby

A new row, `autonomy-route`, reads `none` at `off` and `lym` at `halts` and `full`, with an unread column of `full`.
Routing to the module at an unread level grants nothing, since the module reads each item's own row with its unread column,
so `full` is the most restrictive column for this row.
`internal/orchroute` gains one rule that every resolution of an orch for a run's post applies:
`orchroute.Asker` for `lym creel post --parent`, and `orchroute.FromPair`, `orchroute.From` and `orchroute.Destination` as `internal/orchcli`'s notify paths use them for a run.
These paths carry the driver's halt notices, loom row notices, the raddle verbs' notices, the pre-push halt, the parent-seat asks, the Drift judge's asks, and the arbiter's and tackler's hand-ons.

The rule resolves to the module of the dobby that drives the run, which is that of the run's parent worktree, never of the orch the walk would reach.
It does so when all of these hold:

- the post names a run's task slug: the sender's task slug for a strand sender, else the post's `PostTags.Run`;
- `autonomy-route` gives `lym` at that task's level, read through the per-task lookup with that slug;
- that dobby is live, as its lock reads;
- the module's tick record is younger than `autonomyengine.StaleAfter` (new), as the Bound below says;
- the module's program has read.

Every `internal/orchcli` notice path for a run sets `PostTags.Run`.
`NotifyAsker`, which carries a run's hold notice, and `NotifyFrom`, which carries an absent pair's notice, set none today (`internal/orchcli/notify.go`).
Each gains the run's slug when its notice is about a run.

Otherwise the post resolves to the orch as today.
It resolves to the orch as today in these cases too:

- a post signed as an autonomy module;
- a post from a beam or the prime itself, such as a beam orch's post to the prime orch;
- a run whose parent is another run, not an orch.

Creel counts an open question, chases it and holds its asker's turn end only while a strand holds it (Constraints).
A rerouted question keeps all three through two changes to creel (new):
`isOpenQuestion`, and so `AwaitsReply` and `OpenQuestions`, count a question an autonomy module's program holds as its asker's open question;
and a verb (new) lets a program settle unanswered a question it holds, as the module's settles below and in D4 do.
No verb does so today: creel's only settles a program makes are the Slack relay's `machine-settle`.

- The asker's turn end stays held through `creelcli.AwaitsReplyProbe` until the module relays the reply.
- The module's forward of a question to the orch carries `--expect-reply`.
  A strand holds the forward, so creel's chase runs on it and reaches the orch.
  `isChaseable` stays as it is, so creel never chases the original a program holds.
- The dobby's knock-off reads open questions by the asker's task slug, so it still sees the original.
  Its question stall lists the original through `OpenQuestions`, and its `[dobby chase]` line about it reaches the module through the Orch seam D1 hands to the module
  (`readQuestionStalls` and `chaseStall` in `internal/dobbyengine/knockoff.go`).
  The module takes a chase line for a question it has forwarded or handed to an answerer as no new item, with one log line.
- The original settles when the module relays a reply to it, when its asker is removed, or when the module settles it unanswered.
  When creel settles the module's forward unanswered, after its chases or with the reason `holder-gone`,
  the module settles the original unanswered and mails the orch one information line through D4 naming the question.
  Each tick the module reads, through creel's log filtered by each forward id in its relay record, whether that forward was settled unanswered.
  The `CREEL` sender notice a program that has read receives (`internal/creelengine/doc.go`, Reply discipline) only prompts that read sooner,
  since creel posts the notice once and never retries a failed one.
  The module's settle ends the asker's hold at every level, as creel's own settle of an orch-held question does today.
  While an answerer holds a question, its deadline (D11) and the knock-off bound it.

Creel's `forward` verb does not serve here: it refuses a message the caller has read (`internal/creelengine/doc.go`), and the module reads each item before it acts.

Bound: the reroute changes the receiver only, never the sender's identity or a caller check.
`lym loom decision add --by parent` still takes only an orch on the run's chain.
The module writes a tick record each tick under its `.lym` directory, through `lymdirs`.
The reroute applies only while that record is younger than `autonomyengine.StaleAfter`, a named constant of several dobby ticks.
When the run's dobby is down or its tick record is stale, `orchroute` resolves the post to the orch.
The orch takes it as at `off`: it relays the item to the operator.

A post the module's program holds goes to the orch by a path that does not run in the module once the module stops tending it.
When `orchroute` reroutes a post, it records in a new `PostTags.Fallback` the orch strand the post would have reached.
Each tick, the module marks in creel, through a new verb, each post it holds that it has neither relayed a reply to nor settled.
Creel's sweep (new) moves such a post to its fallback orch strand once its last mark, or its arrival when it has none, is older than `StaleAfter`.
The orch takes it as at `off`.
The move covers a post the module has forwarded or handed to an answerer as well as one it never read.
A moved question is held by a strand, so creel chases it, and the orch's reply goes to the asker directly.
This covers a live but stuck module and a dead dobby alike.
Nothing restarts a dead dobby: the only production caller of `dobbyengine.EnsureLive` is the orch's start (`internal/orchcli/start.go`).
So a dead, stuck or faulty module never widens what is settled without the operator.

Rationale: the orch can only behave the same at every level if a level-dependent item never reaches it bare.
The run's own dobby is the one that lists the run, so it can hold it, start an answerer for it and reach its piecer.

### D4 — The module's mail to the orch, and its reply relay

For an item whose verdict is `orch`, `operator` or `held`, and that no D6 to D11 executor takes, the module mails the orch.
It also mails the orch for an item no row covers, and for a cold agent's hand-on.
Each mail is one line within creel's line limit, opening `[autonomy] <kind> <slug>:`.
It carries the original's `PostTags`: its run, so a pair's teardown drops the unread forwards of its run,
and its topic, so a newer notice of the same topic supersedes an unread older forward.
A question's forward carries no topic, so a later notice never returns it unread.
The line names a file the module writes under its directory in the worktree's `.lym` tree, through `lymdirs`.
The file holds two parts:

- the instruction, rendered from a stencil per item kind and verdict and read at call time through `stencilstore`:
  `orch` to settle it yourself, `operator` to relay it to the operator, `held` to hold the run, and none for information;
- under it, the original message, quoted as data with its sender named.
  The quote's fence is longer than the longest backtick run in the message, so the message cannot close it.
  The module quotes a run notice without the `; autonomy: <level>` stamp `orchcli.StampAutonomy` appends, since its instruction already applies the level.
  A halt line's `settle:` field stays in the quote, and the orch acts on the module's instruction, never on a level or `settle:` field inside quoted data (D5).

The instruction carries the rules `role-autonomy.md` held for that item.
At `full` these include the narrower reading of a design question and the knock-off classes for a halt.
A held hand-on carries its findings.

The orch answers the module's mail with `lym creel post --reply <id>`.
The module relays that answer to the original message's sender as a reply to its id, signed as the module.
The reply holds an instruction naming the orch as the answer's author, and under it the orch's answer quoted as data.
Each forward's id is mapped to its original id in a tolerant record under the module's directory, written through `internal/state`.
So a dobby that re-execs or restarts between the forward and the reply still relays it.
An entry is removed once its reply is relayed or its original is settled, so the record does not grow without bound.
When the original's asker is gone, settled by creel as `asker-gone`, or its run is no longer under this dobby,
the module drops the reply with one log line and a `lym-settle` event, settles the original unanswered if it is still open, and removes the entry.

Bound: only the instruction is lym's text.
A quoted message and a relayed answer are data under it.
The orch's relayed answer carries the orch's authority, as its own post would, and the answerer's carries none of its own (D11).
So the text of an agent, the orch or the answerer never gains the module's authority.
The instruction never names a step the item's row does not give the orch.

Rationale: per-item instruction text replaces the role file without the orch reading any level.
The relay keeps the asker's trust chain intact: the reply comes from lym's program, and its instruction names whose answer it quotes.

### Added after Discussion (parent, 2026-12-06): D1 dobby acceptance test lives in beamcli

Decision: The D1 dobby acceptance test runs as a case of internal/beamcli#TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy, not in internal/dobbyengine.

Rationale: The hand-off is wired in beamcli's unexported hubDobbyDepsStarting, and dobbyengine cannot import autonomyengine.

### Added after Discussion (parent, 2026-12-06): autonomyengine module test at tier0

Decision: The internal/autonomyengine module test runs at tier0, not tier1.

Rationale: It spawns nothing, and PATTERN-test-speed puts a test at the lowest tier that fits.

## Constraints

- `PATTERN-autonomy-table`: every new row lives in `internal/stopclass`, and every site asks `stopclass.Decide`, the reroute in `internal/orchroute` included.
  Neither the module nor `orchroute` compares a level, and `TestAutonomyLevels_ComparedOnlyInStopclass` must still pass.
  This entry changes as listed below, because the orch's role text no longer renders the table.
- `PATTERN-agent-addressing`: the module's names are built through `internal/agentname`, and every message goes through creel.
- `PATTERN-stencil-ownership`: the module's and the answerer's stencils are read at call time through `stencilstore`.
- `PATTERN-shuttle-provider-seam` and `PATTERN-reed-panes`: the answerer starts through `shuttleengine` in a pane, never headless, as the piecer does.
- `PATTERN-lym-files` and `PATTERN-tolerant-records`: the forward files and the relay record live under `.lym`, named through `lymdirs`, and the record is written through `internal/state`.
- `PATTERN-hub-events`: every module action records its event through `internal/hubevents`.
- `PATTERN-config-layers` and `PATTERN-config-key-names`: `beam.answerer` and `beam.answerer_timeout_min` are per-worktree keys.
  They are read through `dobbyengine`'s lookup and named by `configengine`'s key-name helper.
- Fact, from `internal/creelengine`'s package doc and `internal/creelengine/fold.go`: a program becomes a receiver once it has read, and the readers are journaled, so a program stays a receiver after its process ends.
  `creelcli.NewProgramClient` and its scoped form give a Go client that reads, posts and posts tagged as a program.
- Fact, from `internal/creelengine/verbs.go`: a message must fit one hook delivery, and a longer one is refused with the way forward of mailing a file's path.
- Fact, from `internal/creelengine/chase.go` and `internal/creelengine/verbs.go`: the chase and the open-question count run only on a message a strand holds.
  `isChaseable` and `isOpenQuestion` both need a strand holder, and `AwaitsReply` counts a question its strand asked only when `isOpenQuestion` does.
- Fact, from `internal/orchcli/notify.go`: halt and row notices resolve their orch through `orchroute.FromPair`, `orchroute.From` and `orchroute.Destination`.
  Only `lym creel post --parent` and the hold notice use `orchroute.Asker`.
- Fact, from `internal/stopclass/actions.go` and commit `8564908b9`: `budget-accept` reads `none` at `full` by design.
  At `full` the `accept-held` row is `held`, so no accept passes a round over an open BLOCKING finding.

## Auto-mode assumptions

- The entry says `role-autonomy.md` holds instructions "that apply only at `full`".
  It applies at `halts` too, so the module covers `halts` as well (D3, D4), as the entry's "the same at every level" asks.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - carried-fallback-markedat-untested (class design, severity MEDIUM, open in rounds 1)
  - dobby-line-loses-topic (class design, severity MEDIUM, open in rounds 1)
  - dropped-beam-no-relay-check (class design, severity MEDIUM, open in rounds 1)
  - failed-first-run-listing-settles-forwards (class design, severity MEDIUM, open in rounds 1)
  - failing-message-blocks-mailbox (class design, severity MEDIUM, open in rounds 1)
  - forward-missing-run-tag (class design, severity MEDIUM, open in rounds 1)
  - kind-rules-contradict-operator-held-frames (class consistency, severity MEDIUM, open in rounds 1)
  - run-notice-rules-name-stripped-level (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- Test, tier1, `internal/orchroute`: one broad table of a run's posts covers the routing.
  A `--parent` post and a halt notice from a run at `halts`, at `full` and at an unread level resolve to the module of the run's own dobby, while that dobby is live and its program has read.
  So do a run's hold notice and an absent pair's halt notice, by their run tag.
  The same posts at `off`, with that dobby down or its tick record stale, signed as the module, or from a beam itself resolve to the orch strand.
  A beam's run resolves to the scoped name. (D2, D3)
- Test, tier1, `internal/autonomyengine` (new): a question to the module at `halts` is mailed to the orch as one line naming a file.
  The file holds the `orch` instruction and the question quoted in a fence the question's own backticks cannot close.
  The orch's reply reaches the asker as a reply to the original id, signed as the module, across a module restart between forward and reply.
  A rerouted `--expect-reply` question holds the asker's turn end until the relayed reply.
  At `halts`, a forward the orch never answers is settled unanswered by creel's chases, the module then settles the original unanswered,
  `OpenQuestions` no longer lists it, and the asker's turn end is released.
  The same holds when creel settles the forward with the reason `holder-gone`.
  A `[dobby chase]` line for a forwarded question adds no item. (D3, D4)
- Test, tier1, `internal/dobbyengine`: at `halts`, a dead-driver run notice reaches the orch only through the module, with the `orch` instruction.
  At `off` it reaches the orch as today. (D1, D3)
