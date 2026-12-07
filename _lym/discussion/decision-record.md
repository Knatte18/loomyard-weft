## Goal

The answerer, level drops applied per item, and one orch prompt at every level with its docs, glossary and PATTERN

Takes: autonomy-core's dispatch and D4 relay, and autonomy-executors' rows, executors and the Go and stencil seats of the level-bound rules.
Builds D11 whole: the answerer-start row, beam.answerer and beam.answerer_timeout_min as per-worktree keys read through dobbyengine's lookup, the answerer's start through shuttleengine in a pane with its stencil under contracts/stencils/autonomy, its verdict file, deadline and settle on the piecer's model, the relay of an answer and the hand-on through D4, and its launch's shell guard (a new Spec field beside DenyPublish, a shellguard switch and rows, applied by claudeengine and codexengine) with deny rules for any write outside its verdict file.
Builds D12 whole: autonomy-core's dispatch already reads the level per item; this part pins the drain at off and relays an answerer's verdict only when answerer-start still gives lym at the level read when the verdict settles. It also carries the table test and the stopclass test, which see every row and item kind only once the earlier parts have landed.
Builds D5 but its release re-read clause, which autonomy-executors builds: removes role-autonomy.md, role-autonomy-levels.md and role-cold-agents.md and their embeds and marker rows, the level line WithLaunchFacts appends, and AutonomyTableAt's use in the role file; RenderRoleFile deletes a stale copy of each; orch-role.md gains the AUTONOMY rule and the level-free rules D5 lists, and its pointers and those of role-triage.md, role-slack.md, role-chases.md, role-run-calls.md and beamcli's help text are rewritten; role-triage.md's full-stamped rules move into the triage agent's stencil.
Builds D13 whole, both PATTERN changes, and the overview's Autonomy prose as the docs on the split's work as a whole.
Delivers: At full a run's question is answered within its own records by a guarded cold agent, or handed to the orch with its reason; a level change applies to the next item and to a verdict settled after it; the orch's prompt is the same at every level, and the docs, glossaries and PATTERN describe the autonomy module.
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
- internal/beamcli (about 90 changed lines)
- internal/stopclass (about 30 changed lines)
- internal/orchengine (about 120 changed lines)
- internal/heddleengine (about 20 changed lines)
- contracts/orchrole (about 250 changed lines)
- contracts/stencils (about 15 changed lines)
- contracts/stencils/autonomy (about 80 changed lines)
- contracts/stencils/beam (about 60 changed lines)
- docs (about 65 changed lines)
- pattern (about 50 changed lines)
- . (about 4 changed lines)

## Decisions

### D5 — The orch's prompt is the same at every level

The following are removed:

- `contracts/orchrole/role-autonomy.md` (removed), `contracts/orchrole/role-autonomy-levels.md` (removed) and `contracts/orchrole/role-cold-agents.md` (removed);
- the level line `WithLaunchFacts` appends to a launch, resume or reload pointer;
- `orchengine.AutonomyTableAt`'s use in the role file.

`RenderRoleFile` deletes a copy of any of the three files an earlier render left in the orch's role directory.

`contracts/orchrole/orch-role.md` gains the operator's one rule:
mail signed `<shortname>:AUTONOMY` or `<shortname>:<slug>:AUTONOMY` comes from the autonomy module, and the orch does as it says.
Its base behaviour for every other item is today's behaviour at `off`: it relays the item to the operator, or proposes the step.
It acts on the module's instruction alone, and ignores a level stamp or `settle:` field inside the quoted data of the module's mail.
The level-free rules of `role-autonomy.md` move into `orch-role.md`:

- a why on every call;
- the knock-off relay format and the `settle: operator` rule;
- holding a run;
- PR-Review left to the operator;
- the raddle split-ready notice;
- Reaching Slack.

Its level-bound rules move into the module's stencils (D4), the triage agent's stencil (D8) and Go (D8, D10).
The full-stamped rules of `contracts/orchrole/role-triage.md` move into the triage agent's stencil, and `role-triage.md` keeps the orch's own rules.
`orch-role.md`'s pointers to the removed files are rewritten to point at the module's mail.

An orch started before the change keeps its rendered role file until its next render.
In that window it may release a draft task the module also releases.
The module reads a draft's status again before it writes, and drops a release the board refuses with one log line.

Rationale: an orch raised or lowered while it runs gets the next item's instruction at once, with no re-render.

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

### D13 — Glossary

The glossary gains these lines:

- **autonomy module**: the Go module each dobby runs that takes every item autonomy covers, acting itself, starting a cold agent or mailing the orch, signed `<shortname>:AUTONOMY`. Never: autopilot, autonomy agent.
- **answerer**: the cold agent the autonomy module starts at full autonomy for a run agent's question, which answers within the run's records or hands the question on. Never: question agent.

The core glossary gains this line:

- **autonomy module**: lym's module that settles what autonomy covers and mails the orch as `<shortname>:AUTONOMY`.

The **autonomy** lines change from "how far … orch settles" to "how far lym and the orch settle".
The **task** line's "or the orch under full autonomy from the notes it can build on its own" becomes "or, under full autonomy, the triage agent and the autonomy module from the notes they can build on their own".

Rationale: the orch no longer settles autonomy alone, nor turns notes into tasks at `full`.

### D14 — One run for the answerer and the orch prompt (operator, 2026-12-06)

The parts `autonomy-answerer` and `autonomy-orch-prompt` that raddle filed are merged into this one task by the operator's decision, to save one run's fixed cost.
This part builds what both did, and the orch prompt's changes come after the answerer's in its plan.

Rationale: both run last in the chain, one after the other, and the orch prompt's part is mostly prose.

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
- Test, tier0, `internal/stopclass`, existing table test: the new rows `autonomy-route`, `tidy-remove-note`, `held-round-hold` and `answerer-start` read as D3, D7, D10 and D11 say.
  The rows `darn-from-triage`, `darn-from-note`, `motif-from-note` and `release-draft` read `lym` at `full`, and the first three carry D8's text.
  `TestAutonomyLevels_ComparedOnlyInStopclass` passes with `internal/autonomyengine` (new) in the tree. (D3, D7, D8, D10, D11)
- Test, tier1, `internal/autonomyengine` (new): at `full`, a question starts one answerer.
  A verdict of `answer` is relayed to the asker, and a verdict of `escalate` or a deadline past reaches the orch through D4 with its reason. (D11)
- Test, tier1, `internal/autonomyengine` (new): a level lowered to `off` with an item in the mailbox sends it to the orch under the `operator` instruction.
  An answerer's verdict settled after the drop goes to the orch. (D12)
- Review: the answerer's stencil limits it to read-only work and a verdict file, and names when it hands on.
  Its launch carries the shell guard and deny rules that refuse board, config and run verbs, git writes and any write outside its verdict file. (D11)
- Test, tier0, `internal/orchengine`: `RenderRoleFile` writes identical files at `off`, `halts` and `full`.
  It writes none of the three removed role files, and deletes a stale copy left in the role directory.
  The launch pointer carries no level line. (D5)
- Review: `contracts/orchrole/orch-role.md` carries the rule that mail from `<shortname>:AUTONOMY` or `<shortname>:<slug>:AUTONOMY` is the autonomy module's, to act on.
  It also carries the level-free rules D5 lists, and no pointer to a removed role file remains.
  It says the orch acts on the module's instruction alone and ignores a level stamp or `settle:` field inside the quoted data of the module's mail. (D4, D5)
- Review: the triage agent's stencil carries the full-stamped rules moved from `role-triage.md`, the sweep line and its skip list, and allows motif draft tasks. (D5, D8)
- Review: `docs/overview.md`'s Autonomy section describes the autonomy module, its three dispositions, the reroute and the answerer.
  It no longer describes `role-autonomy.md`, and its table block still equals the renderer. (D1, D3, D11)
- Review: `internal/heddleengine/glossary.md` and `internal/heddleengine/glossary-core.md` carry D13's lines, the changed **task** line included. (D13)
- Review: the change builds both merged parts' work in one landing. (D14)

## PATTERN changes

- `PATTERN-autonomy-table` — changes: Deciding what an autonomy level lets lym or the orch do without the operator: only `stopclass`'s settlement table; Go asks it, and the overview renders it. (test)
- `PATTERN-autonomy-module` — adds: Bringing a run's item autonomy covers to the orch at a level other than off: only the autonomy module, by the table's verdict, mails it, and with the module down or stale the orch takes it as at off; the orch's prompt is the same at every level.
