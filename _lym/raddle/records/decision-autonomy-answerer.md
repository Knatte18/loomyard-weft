## Goal

The answerer: a cold agent that answers a run's question at full, and level drops applied per item

Takes: autonomy-core's dispatch and D4 relay, and autonomy-executors' rows and executors. Builds D11 whole: the answerer-start row, beam.answerer and beam.answerer_timeout_min as per-worktree keys read through dobbyengine's lookup, the answerer's start through shuttleengine in a pane with its stencil under contracts/stencils/autonomy, its verdict file, deadline and settle on the piecer's model, the relay of an answer and the hand-on through D4, and its launch's shell guard (a new Spec field beside DenyPublish, a shellguard switch and rows, applied by claudeengine and codexengine) with deny rules for any write outside its verdict file. Builds D12 whole: autonomy-core's dispatch already reads the level per item; this part pins the drain at off and relays an answerer's verdict only when answerer-start still gives lym at the level read when the verdict settles. It also carries the table test and the stopclass test, which see every row and item kind only once the earlier parts have landed.
Delivers: At full a run's question is answered within its own records by a guarded cold agent, or handed to the orch with its reason; a level change applies to the next item and to a verdict settled after it.
Exports: the answerer's Spec guard field and shellguard switch (set by the module's answerer spec, applied by claudeengine and codexengine, in this part); beam.answerer and beam.answerer_timeout_min (read by the module's answerer start, in this part); stopclass's answerer-start row (asked by the module, in this part)

## Scope

The part changes these packages:

- internal/autonomyengine (about 600 changed lines)
- internal/shuttleengine (about 60 changed lines)
- internal/shellguard (about 120 changed lines)
- internal/shuttleengine/claudeengine (about 80 changed lines)
- internal/shuttleengine/codexengine (about 60 changed lines)
- internal/shuttleparity (about 20 changed lines)
- internal/dobbyengine (about 80 changed lines)
- internal/beamsetting (about 20 changed lines)
- internal/hubgeom (about 10 changed lines)
- internal/beamcli (about 80 changed lines)
- internal/stopclass (about 30 changed lines)
- docs (about 5 changed lines)
- contracts/stencils (about 10 changed lines)
- contracts/stencils/autonomy (about 80 changed lines)

## Decisions

### D11 — The answerer answers a run agent's question at `full`

A new cold agent, the answerer, takes a question a run's agent posts to its parent with `--expect-reply`.
A new row, `answerer-start`, reads `none` at `off` and `halts` and `lym` at `full`.
The module starts one answerer per question, through `shuttleengine`, with a stencil under `contracts/stencils/autonomy/` (new).
Its model comes from a new per-worktree key, `beam.answerer`, and its deadline from `beam.answerer_timeout_min`.

The answerer reads the run's board entry, its decision record and any `Added after Discussion` entries, its plan and the repository, all read-only.
It answers only within them.
For example, it allows the measurement calls the entry asks for, within the limits the entry or record states, or it says how to run the trial the record describes.
It writes its answer or its hand-on to a verdict file.
The module relays the answer to the asker as a reply to the question's id, signed as the module, with the answer quoted as data.
The module's instruction above it names the answer as the answerer's reading of the run's records,
which grants nothing the entry or record does not already state.

It hands the question on to the orch through D4, with its reason, in these cases:

- the question asks a design choice the record leaves open;
- it widens scope;
- it needs a view across runs, such as a checkout of another commit;
- the answerer finds itself in doubt;
- it outlives its deadline.

Bound: the answerer posts nothing itself and writes no file but its verdict.
It runs no verb that changes a run, the board or config, and records no decision.
Its launch enforces that, beyond its stencil: its shuttle spec carries a shell guard (new) refusing board, config and run verbs and git writes,
and deny rules refusing an edit or write outside its verdict file.
The piecer's spec, `dobbyengine.PiecerSpec`, carries none today; `shuttleengine.Spec.DenyPublish` is the model for a per-run guard.
At `halts` the question goes to the orch through D4, as the `design-question` row gives it.

Rationale: the two questions the entry names need only the run's own records, which a cold agent reads as well as the orch.

### D12 — A level change applies to the next item

The module reads the level per item, at the time it takes the item.
When a level drops to `off`, the module still drains its mailbox.
Each item left in it goes to the orch through D4 under the item's `off` verdict.
An answerer already in flight finishes.
Its verdict is relayed only when `answerer-start` still gives `lym` at the level read when the verdict is settled, and otherwise goes to the orch through D4.
A piecer or triage agent already in flight finishes under the rows it started under, as today.

Rationale: the entry's fault was a level that took effect only when the orch started.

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

## Acceptance criteria

- Test, tier0, `internal/autonomyengine` (new): a table of item kinds against each level, unread included, gives the disposition D1 names.
  The table covers a halt notice, a question, a hand-on, a run notice, a plain report, a stale ruling note, a draft task and a held round, and each verdict comes from `stopclass.Decide`. (D1, D12)
- Test, tier0, `internal/stopclass`, existing table test: the new rows `autonomy-route`, `ruling-note-prune`, `tidy-remove-note`, `held-round-hold` and `answerer-start` read as D3, D6, D7, D10 and D11 say.
  The rows `darn-from-triage`, `darn-from-note`, `motif-from-note` and `release-draft` read `lym` at `full`, and the first three carry D8's text.
  `TestAutonomyLevels_ComparedOnlyInStopclass` passes with `internal/autonomyengine` (new) in the tree. (D3, D6, D7, D8, D10, D11)
- Test, tier1, `internal/autonomyengine` (new): at `full`, a question starts one answerer.
  A verdict of `answer` is relayed to the asker, and a verdict of `escalate` or a deadline past reaches the orch through D4 with its reason. (D11)
- Test, tier1, `internal/autonomyengine` (new): a level lowered to `off` with an item in the mailbox sends it to the orch under the `operator` instruction.
  An answerer's verdict settled after the drop goes to the orch. (D12)
- Review: the answerer's stencil limits it to read-only work and a verdict file, and names when it hands on.
  Its launch carries the shell guard and deny rules that refuse board, config and run verbs, git writes and any write outside its verdict file. (D11)
