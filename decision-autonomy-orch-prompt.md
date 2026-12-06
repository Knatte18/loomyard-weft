## Goal

One orch prompt at every level: remove role-autonomy.md, docs, glossary and PATTERN

Takes: The module's mail (autonomy-core), the Go and stencil seats of the level-bound rules (autonomy-executors) and the answerer (autonomy-answerer). Builds D5 but its release re-read clause, which autonomy-executors builds: removes role-autonomy.md, role-autonomy-levels.md and role-cold-agents.md and their embeds and marker rows, the level line WithLaunchFacts appends, and AutonomyTableAt's use in the role file; RenderRoleFile deletes a stale copy of each; orch-role.md gains the AUTONOMY rule and the level-free rules D5 lists, and its pointers and those of role-triage.md, role-slack.md, role-chases.md, role-run-calls.md and beamcli's help text are rewritten; role-triage.md's full-stamped rules move into the triage agent's stencil. Builds D13 whole, both PATTERN changes, and the overview's Autonomy prose as the docs on the split's work as a whole.
Delivers: The orch's prompt is the same at every level, and the docs, glossaries and PATTERN describe the autonomy module.
Exports: no new symbol, field or flag

## Scope

The part changes these packages:

- internal/orchengine (about 120 changed lines)
- contracts/orchrole (about 250 changed lines)
- contracts/stencils (about 5 changed lines)
- contracts/stencils/beam (about 60 changed lines)
- internal/beamcli (about 10 changed lines)
- docs (about 60 changed lines)
- internal/heddleengine (about 20 changed lines)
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

## PATTERN changes

- `PATTERN-autonomy-table` — changes: Deciding what an autonomy level lets lym or the orch do without the operator: only `stopclass`'s settlement table; Go asks it, and the overview renders it. (test)
- `PATTERN-autonomy-module` — adds: Bringing a run's item autonomy covers to the orch at a level other than off: only the autonomy module, by the table's verdict, mails it, and with the module down or stale the orch takes it as at off; the orch's prompt is the same at every level.
