# Decision record: autonomy-module

## Goal

Move autonomy out of the orch's prompt into a Go module the dobby drives, so the orch behaves the same at every autonomy level.
For each item autonomy covers, the autonomy module does one of three things, by the settlement table's verdict:
it acts itself when the step is mechanical, it starts a dedicated cold agent, or it mails the orch, signed `<shortname>:AUTONOMY`.
`role-autonomy.md` goes away, and the orch's prompt carries one level-free rule in its place:
mail from the autonomy module's sender comes from lym, and the orch does as it says.

Each call the entry saw the orch take at `full` gets a seat that is not the orch:

- removing a ruling note after its run landed, and removing a duplicate ruling note: lym (D6);
- the tidy agent's note removals: the tidy agent itself (D7);
- promoting and releasing an upkeep bug note: the triage agent bundles it, and lym releases it (D8);
- recording `No test seam` or `No bug fixed` for a dead-code removal the tidy agent filed: no call is needed (D9);
- a budget or hard-cap escalation the arbiter may not settle at `full`: lym holds the run, and the orch never flips autonomy (D10);
- granting a research run's measurement calls, and answering a writer's question about its trial: the answerer, a new cold agent (D11).

## Scope

In:

- A new package, `internal/autonomyengine` (new).
  It holds the autonomy module's item kinds, its dispatch, its mailbox reading, its relay and its new executors.
- Routing to the module every level-dependent line that reaches an orch today: a run's posts to an orch parent and the dobby's own lines.
- New and changed settlement-table rows in `internal/stopclass`.
- Stencils for the module's mail and for the answerer, under `contracts/stencils/autonomy/` (new).
- The orch role files, the tidy and triage agents' stencils, `docs/overview.md`'s Autonomy section, the glossary and its core, and the PATTERN changes below.

Out:

- Moving the piecer, the triage agent, the intake agent or the knock-off post out of `internal/dobbyengine`.
  They already ask the table.
  The module reaches them through seams, and they stay where they are.
- Any change to who may cancel a run, set autonomy, set a hub-wide key, end a pull request's review or approve a raddle split.
  Those rows stay the operator's.
- Mail between runs, such as a run's parent that is another run rather than an orch.
- The landing queue, PR-Review and Slack's relay itself.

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
`internal/orchroute` gains one rule that every resolution of an orch for a run's post applies:
`orchroute.Asker` for `lym creel post --parent`, and `orchroute.FromPair`, `orchroute.From` and `orchroute.Destination` as `internal/orchcli`'s notify paths use them for a run.
These paths carry the driver's halt notices, loom row notices, the raddle verbs' notices, the pre-push halt, the parent-seat asks, the Drift judge's asks, and the arbiter's and tackler's hand-ons.

The rule resolves to the module of the dobby that drives the run, which is that of the run's parent worktree, never of the orch the walk would reach.
It does so when all of these hold:

- the post carries the run's task slug;
- `autonomy-route` gives `lym` at that task's level, read through the per-task lookup with that slug;
- that dobby is live, as its lock reads;
- the module's program has read.

Otherwise the post resolves to the orch as today.
It resolves to the orch as today in these cases too:

- a post signed as an autonomy module;
- a post from a beam or the prime itself, such as a beam orch's post to the prime orch;
- a run whose parent is another run, not an orch.

Creel's chase of a question starts once its holder reads it, so the chase of a rerouted question reaches the module.
The module takes a chase line for a question it has forwarded or handed to an answerer as no new item.
The module's forward of a question to the orch carries `--expect-reply`, so the orch-side chase runs on it.
The dobby's knock-off of a question left unanswered past its chase reads open questions by the asker's task slug, so it still sees the question.

Bound: the reroute changes the receiver only, never the sender's identity or a caller check.
`lym loom decision add --by parent` still takes only an orch on the run's chain.
When the run's dobby is down, the post goes to the orch, and the orch takes it as at `off`: it relays the item to the operator.
So a dead or faulty module never widens what is settled without the operator.
Posts already in a dead dobby's mailbox wait until `dobbyengine.EnsureLive` starts the dobby again, which reads them first.

Rationale: the orch can only behave the same at every level if a level-dependent item never reaches it bare.
The run's own dobby is the one that lists the run, so it can hold it, start an answerer for it and reach its piecer.

### D4 — The module's mail to the orch, and its reply relay

For an item whose verdict is `orch`, `operator` or `held`, and that no D6 to D11 executor takes, the module mails the orch.
It also mails the orch for an item no row covers, and for a cold agent's hand-on.
Each mail is one line within creel's line limit, opening `[autonomy] <kind> <slug>:`.
The line names a file the module writes under its directory in the worktree's `.lym` tree, through `lymdirs`.
The file holds two parts:

- the instruction, rendered from a stencil per item kind and verdict and read at call time through `stencilstore`:
  `orch` to settle it yourself, `operator` to relay it to the operator, `held` to hold the run, and none for information;
- under it, the original message, quoted as data with its sender named.
  The quote's fence is longer than the longest backtick run in the message, so the message cannot close it.

The instruction carries the rules `role-autonomy.md` held for that item.
At `full` these include the narrower reading of a design question and the knock-off classes for a halt.
A held hand-on carries its findings.

The orch answers the module's mail with `lym creel post --reply <id>`.
The module relays that answer to the original message's sender as a reply to its id, signed as the module.
Each forward's id is mapped to its original id in a tolerant record under the module's directory, written through `internal/state`.
So a dobby that re-execs or restarts between the forward and the reply still relays it.

Bound: only the instruction is lym's text.
The quoted message is data under the parent directive, so an agent's text never gains the module's authority.
The instruction never names a step the item's row does not give the orch.

Rationale: per-item instruction text replaces the role file without the orch reading any level.
The relay keeps the asker's trust chain intact, since a reply from lym's program is lym's own.

### D5 — The orch's prompt is the same at every level

The following are removed:

- `contracts/orchrole/role-autonomy.md` (removed), `contracts/orchrole/role-autonomy-levels.md` (removed) and `contracts/orchrole/role-cold-agents.md` (removed);
- the level line `WithLaunchFacts` appends to a launch, resume or reload pointer;
- `orchengine.AutonomyTableAt`'s use in the role file.

`RenderRoleFile` deletes a copy of any of the three files an earlier render left in the orch's role directory.

`contracts/orchrole/orch-role.md` gains the operator's one rule:
mail signed `<shortname>:AUTONOMY` or `<shortname>:<slug>:AUTONOMY` comes from the autonomy module, and the orch does as it says.
Its base behaviour for every other item is today's behaviour at `off`: it relays the item to the operator, or proposes the step.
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

### D6 — lym prunes stale and duplicate ruling notes at `full`

A new row, `ruling-note-prune`, reads `none` at `off` and `halts` and `lym` at `full`.
Each tick at `full`, the module removes, with a why, a board note under its worktree titled `Decision for <slug>:` once task `<slug>` has landed.
It also removes a duplicate: of two or more notes whose body opens `The arbiter of run` and whose titles and bodies are both equal, it keeps the oldest.

Bound: only notes of kind `note` titled `Decision for <slug>:` are removed.
A note whose task has not landed stays, even when the task has left the board, since a re-filed task under the same slug still reads it.
A note that is a Sketch, is parked or carries `outsider_text` stays.
A parent's decision note, one whose body does not open `The arbiter of run`, is never removed as a duplicate.

Rationale: both removals are mechanical, and the orch spent turns on them.

### D7 — The tidy agent removes notes itself at `full`

A new row, `tidy-remove-note`, reads `operator` at `off` and `halts` and `lym` at `full`.
At `full` the tidy agent's stencil lets it remove a note whose work a landed task's commit already did, with a why naming the commit.
At `off` and `halts` it lists the note in its report, as it does today.

Bound: never a task, a project, a Sketch, a parked entry or one carrying `outsider_text`.
Removing a note whose work is only partly done stays a report line.

Rationale: the tidy agent asked the orch to remove notes only because its stencil forbade it.
The removal needs only the landed commit and the note, which the agent already reads.

### D8 — Notes become tasks without the orch at `full`

At `full`, the rows `darn-from-triage`, `darn-from-note`, `motif-from-note` and `release-draft` change from `orch` to `lym`.
The `triage-agent-darn` row's text widens to darn or motif draft tasks.
The orch's Releasing notes pass is replaced by two steps.

1. **Bundling.**
   Each tick, the module gathers the notes the pass covered, if no triage agent is in flight for the worktree:
   notes past `beam.triage_wait_h` that triage did not take, and notes of types outside triage.
   It hands them to the triage agent on a sweep line.
   The agent groups and bundles them as it does triaged notes, and makes draft tasks of recipe `darn`, or `motif` for a note that needs a Discussion.
   These notes are skipped, as the Releasing notes pass skipped them:
   - a Sketch;
   - a note carrying `outsider_text`, `parked` or `triage_skip`;
   - a note whose work needs a project or profile `wide`;
   - any note titled `Decision for <slug>:`.

   A note the tidy agent removed between the read and the merge is dropped from its group.
2. **Release.**
   The module releases each draft task under its worktree that is not parked, whether triage or the sweep made it.
   It writes `depends_on` mechanically:
   each running or released task that shares a module label with it, and each task this pass releases ahead of it that shares one.
   Module labels are the board config's label vocabulary, and type labels are its type list, which `internal/loomcli/raddlecontext.go` already reads.
   It drops a candidate that already waits on the task, since the board refuses a cycle.
   It applies the pass's project rule: a task in any other project is released only through its project, once every draft member qualifies.

Every write carries a why naming the notes, the draft task or the project.
The module posts one status line per release to the orch through D4 for information, opening `released <slug>:`, and never to Slack.

Bound: the module never promotes a note itself.
Only the triage agent makes draft tasks, under its existing rows.
The module never sets profile `wide`, makes a project or lifts a park.
A tidy agent's upkeep `bug` note flows through the same steps, since triage covers `bug` at `full`.

Rationale: bundling needs judgment, and the triage agent already holds those rules.
Release and its `depends_on` rule are mechanical.

### D9 — A dead-code note the tidy agent files is no bug

The tidy agent's upkeep fragment files a dead-code removal note labelled `enhancement`, not `bug`.
Its run then meets no red-first gate, and no `No bug fixed` record is needed.
Upkeep gate failures stay `bug` notes.
A `bug` entry filed another way still halts at the red-first gate, and its halt reaches the orch through D4.

Rationale: removing dead code fixes no fault.
The `bug` label made every such run halt for a parent call that is always the same.

### D10 — lym holds a round the table holds at `full`

A new row, `held-round-hold`, reads `none` at `off` and `halts` and `lym` at `full`.
Two items at `full` trigger it:

- an arbiter hand-on with no open option, such as a budget escalation whose accept the table gives nobody at `full`, or a round over an unreadable input;
- a halt notice reading `settle: operator`, as a hard-cap round `AwaitsOperator` keeps makes, which lym already posts to Slack as a knock-off.

For a hand-on, the module holds the run with `lym tender pause --hold`, with a note naming the open BLOCKING findings or the unread input and the way forward.
It then posts one `[operator] held <slug>:` line to `<shortname>:SLACK`.
For a `settle: operator` halt it holds the run the same way and posts nothing more, since the knock-off already stands.
When the hold is refused because another machine owns the run, the knock-off or held line stands alone.
The `budget-accept` and `accept-held` rows do not change.

Bound: it holds only on those two items.
It never accepts or continues a round.
It never changes `beam.autonomy`, which the `set-autonomy` row keeps the operator's.
Its hold notice is signed as the module, so D3 sends it to the orch.

Rationale: the table holds such a round at `full` by design.
The orch's flip to `halts` and back defeated that hold and took an operator-only step.

### D11 — The answerer answers a run agent's question at `full`

A new cold agent, the answerer, takes a question a run's agent posts to its parent with `--expect-reply`.
A new row, `answerer-start`, reads `none` at `off` and `halts` and `lym` at `full`.
The module starts one answerer per question, through `shuttleengine`, with a stencil under `contracts/stencils/autonomy/` (new).
Its model comes from a new per-worktree key, `beam.answerer`, and its deadline from `beam.answerer_timeout_min`.

The answerer reads the run's board entry, its decision record and any `Added after Discussion` entries, its plan and the repository, all read-only.
It answers only within them.
For example, it allows the measurement calls the entry asks for, within the limits the entry or record states, or it says how to run the trial the record describes.
It writes its answer or its hand-on to a verdict file.
The module relays the answer as D4's relay does.

It hands the question on to the orch through D4, with its reason, in these cases:

- the question asks a design choice the record leaves open;
- it widens scope;
- it needs a view across runs, such as a checkout of another commit;
- the answerer finds itself in doubt;
- it outlives its deadline.

Bound: the answerer posts nothing itself and writes no file but its verdict.
It runs no verb that changes a run, the board or config, and records no decision.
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
- Fact, from `internal/creelengine/chase.go`: creel's chase of a question starts once its holder reads it.
- Fact, from `internal/orchcli/notify.go`: halt and row notices resolve their orch through `orchroute.FromPair`, `orchroute.From` and `orchroute.Destination`.
  Only `lym creel post --parent` and the hold notice use `orchroute.Asker`.
- Fact, from `internal/stopclass/actions.go` and commit `8564908b9`: `budget-accept` reads `none` at `full` by design.
  At `full` the `accept-held` row is `held`, so no accept passes a round over an open BLOCKING finding.

## Auto-mode assumptions

- The entry says `role-autonomy.md` holds instructions "that apply only at `full`".
  It applies at `halts` too, so the module covers `halts` as well (D3, D4), as the entry's "the same at every level" asks.

## Open risks

- Scope widened to `halts` (D3): the entry names only `full`.
  Is the parent content that at `halts` too, a run's halts and questions reach the orch through the module's mail rather than bare?

## Acceptance criteria

- Test, tier0, `internal/autonomyengine` (new): a table of item kinds against each level, unread included, gives the disposition D1 names.
  The table covers a halt notice, a question, a hand-on, a run notice, a plain report, a stale ruling note, a draft task and a held round, and each verdict comes from `stopclass.Decide`. (D1, D12)
- Test, `internal/stopclass`, existing table test: the new rows `autonomy-route`, `ruling-note-prune`, `tidy-remove-note`, `held-round-hold` and `answerer-start` read as D3, D6, D7, D10 and D11 say.
  The rows `darn-from-triage`, `darn-from-note`, `motif-from-note` and `release-draft` read `lym` at `full`.
  `TestAutonomyLevels_ComparedOnlyInStopclass` passes with `internal/autonomyengine` (new) in the tree. (D3, D6, D7, D8, D10, D11)
- Test, tier1, `internal/orchroute`: one broad table of a run's posts covers the routing.
  A `--parent` post and a halt notice from a run at `halts`, at `full` and at an unread level resolve to the module of the run's own dobby, while that dobby is live and its program has read.
  The same posts at `off`, with that dobby down, signed as the module, or from a beam itself resolve to the orch strand.
  A beam's run resolves to the scoped name. (D2, D3)
- Test, tier1, `internal/autonomyengine` (new): a question to the module at `halts` is mailed to the orch as one line naming a file.
  The file holds the `orch` instruction and the question quoted in a fence the question's own backticks cannot close.
  The orch's reply reaches the asker as a reply to the original id, signed as the module, across a module restart between forward and reply. (D4)
- Test, tier1, `internal/dobbyengine`: at `halts`, a dead-driver run notice reaches the orch only through the module, with the `orch` instruction.
  At `off` it reaches the orch as today. (D1, D3)
- Test, tier0, `internal/orchengine`: `RenderRoleFile` writes identical files at `off`, `halts` and `full`.
  It writes none of the three removed role files, and deletes a stale copy left in the role directory.
  The launch pointer carries no level line. (D5)
- Test, tier1, `internal/autonomyengine` (new): at `full`, a ruling note whose task has landed is removed, and so is the later of two arbiter notes with equal titles and bodies.
  A note whose task still runs or has left the board unlanded, a parent's decision note for a running task, and a parked note stay.
  At `halts`, nothing is removed. (D6)
- Test, tier1, `internal/autonomyengine` (new): at `full`, a draft task sharing a module label with a running task is released with `depends_on` naming it.
  A type label shared alone adds no edge, and a parked draft stays draft.
  A project's draft member is released only once every member qualifies. (D8)
- Test, tier1, `internal/autonomyengine` (new): at `full`, an arbiter hand-on with no open option holds the run with a note naming its findings and posts one `[operator] held <slug>:` line.
  A `settle: operator` halt holds the run and posts no further line, and `beam.autonomy` is unchanged. (D10)
- Test, tier1, `internal/autonomyengine` (new): at `full`, a question starts one answerer.
  A verdict of `answer` is relayed to the asker, and a verdict of `escalate` or a deadline past reaches the orch through D4 with its reason. (D11)
- Test, tier1, `internal/autonomyengine` (new): a level lowered to `off` with an item in the mailbox sends it to the orch under the `operator` instruction.
  An answerer's verdict settled after the drop goes to the orch. (D12)
- Review: `contracts/orchrole/orch-role.md` carries the rule that mail from `<shortname>:AUTONOMY` or `<shortname>:<slug>:AUTONOMY` is the autonomy module's, to act on.
  It also carries the level-free rules D5 lists, and no pointer to a removed role file remains. (D5)
- Review: the triage agent's stencil carries the full-stamped rules moved from `role-triage.md`, the sweep line and its skip list, and allows motif draft tasks. (D5, D8)
- Review: the tidy agent's stencil allows a note removal at `full` within D7's bound, and the upkeep fragment files a dead-code note as `enhancement`. (D7, D9)
- Review: the answerer's stencil limits it to read-only work and a verdict file, and names when it hands on. (D11)
- Review: `docs/overview.md`'s Autonomy section describes the autonomy module, its three dispositions, the reroute and the answerer.
  It no longer describes `role-autonomy.md`, and its table block still equals the renderer. (D1, D3, D11)
- Review: `internal/heddleengine/glossary.md` and `internal/heddleengine/glossary-core.md` carry D13's lines, the changed **task** line included. (D13)

## PATTERN changes

- `PATTERN-autonomy-table` — changes: Deciding what an autonomy level lets lym or the orch do without the operator: only `stopclass`'s settlement table; Go asks it, and the autonomy module's mail and the overview render it. (test)
- `PATTERN-autonomy-module` — adds: Acting on an item autonomy covers at a level other than off: only the autonomy module, by the table's verdict, acting, starting a cold agent or mailing the orch; the orch's prompt is the same at every level. (test)

## Notes for the plan writer

- The piecer in `internal/dobbyengine` is the model for the answerer's start, verdict file, deadline and settle.
- The executors that stay in `internal/dobbyengine` are reached through seams the beam wiring fills, as the dobby's own `Deps` are.
- `creelcli`'s Go client has no reply method today; the relay needs one.
