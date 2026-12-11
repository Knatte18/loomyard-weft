## Goal

Move the halts and full cells, add cell overrides every Decide caller resolves, and show the resolved table

Takes: The record's D1, D2, D3, D7, D8, D9, D11 and D12 whole, and D10 but for the "Reaching Slack" step, which `autonomy-slack-knockoffs` built. It finds the `slack-operator-only` row's text already changed by that part and gives the row its D7 enforcement, `text` naming `contracts/orchrole/orch-role.md`, while `internal/slackcli/wiring.go` moves to the resolved cell like every other caller. Of D3 it builds the `reports` flags and the orch-role report rule; the rule that a report line reaches Slack only inside a reply rests on the hook and relay the earlier part built.
Delivers: The moved cells, the `blocking-escalate` row, the `reports` flags, a per-row unread verdict and enforcement field in `internal/stopclass`; per-cell overrides under `beam.autonomy_cells`, resolved per cell over the beam chain and the prime's Bolt file, refused outside each row's allowed verdicts and from a task strand's worktree-layer write; `stopclass.Decide` answering the resolved cell for every caller; the Bouncer's one `FullAutonomy` hook split into the spent-budget escalation asking `blocking-escalate` and the hard-cap operator-alone mark asking `accept-held`, with `ExtraRoundOpen` no longer reading the mark; the circling refusal naming an override, an unread place or an unread level, never a change of level; the resolved table in `lym beam autonomy` and its JSON, in the `docs/overview.md` block and in the Bolt page `AUTONOMY.md` the board render writes and the README links; orch role, board-policy and autonomy-stencil prose that names rows and drops every step where the orch changes the level; D12's glossary lines; and `PATTERN-autonomy-table`'s new text and background.
Exports: The one interface the plan fixes is the reading `stopclass.Decide` takes: the level, whether it read, the overrides read with it and whether an override place was unread; its production callers are every current `Decide` site in `internal/sheddriver`, `internal/arbiterstop`, `internal/slackcli`, `internal/loomcli`, `internal/driftengine`, `internal/dobbyengine`, `internal/shedarbiter`, `internal/orchroute`, `internal/autonomyengine`, `internal/loomengine` and `internal/boardengine`, all moved in this part. The per-cell resolver in `internal/dobbyengine` beside `LookupAutonomy`: production caller the `hubgeom.Autonomy*` readers, this part. The `beamsetting` key constant for `autonomy_cells`: production callers `dobbyengine.ConfigSpec`, `configChangeNotice` in `internal/landingshed` and `hubgeom.BoardSettingKeys`, this part. The `blocking-escalate` action and the two Bouncer hooks: set by the wiring in `internal/loomcli` and read by `internal/shedadapters`, this part. `stopclass.RenderActions` over resolved cells and the enforcement: production callers `internal/beamcli/autonomytable.go` and the `AUTONOMY.md` render in `internal/boardengine`, this part.

## Scope

The part changes these packages:

- internal/stopclass (about 450 changed lines)
- internal/beamsetting (about 40 changed lines)
- internal/dobbyengine (about 380 changed lines)
- internal/hubgeom (about 60 changed lines)
- internal/configcli (about 160 changed lines)
- internal/configreg (about 20 changed lines)
- internal/landingshed (about 20 changed lines)
- internal/boardengine (about 260 changed lines)
- internal/beamcli (about 220 changed lines)
- internal/sheddriver (about 40 changed lines)
- internal/arbiterstop (about 50 changed lines)
- internal/slackcli (about 15 changed lines)
- internal/loomcli (about 200 changed lines)
- internal/driftengine (about 15 changed lines)
- internal/shedarbiter (about 15 changed lines)
- internal/orchroute (about 10 changed lines)
- internal/autonomyengine (about 60 changed lines)
- internal/loomengine (about 20 changed lines)
- internal/shedadapters (about 150 changed lines)
- internal/shedrecipe (about 15 changed lines)
- internal/testkit/envkit (about 5 changed lines)
- contracts/orchrole (about 90 changed lines)
- internal/heddleengine (about 25 changed lines)
- contracts/stencils/autonomy (about 25 changed lines)
- docs (about 80 changed lines)
- pattern (about 15 changed lines)

## Decisions

### D1 — The levels mean presence, and only the operator sets one

`halts` is for an operator at the machine, and `full` is for an operator who is away.
The level never follows presence:
a message from the operator, on Slack, by Remote Control or in the pane, never changes the level, and no lym code reads presence to pick a level.
Only the operator sets the level, by hand through the reed toggle, `lym config beam` or a file edit.
No lym prose or refusal tells the orch to change it.
The step in `contracts/orchrole/role-run-calls.md` that drops a task to `halts` in its local layer around an accept goes, since D2 makes it needless.

Rationale: the operator decided the levels mean presence and that lym never changes the level.
A route that changes the level, even for one accept, contradicts that.

### D2 — Cells that move

These cells move:

| Row | `off` | `halts` | `full` |
| --- | --- | --- | --- |
| `accept-held` | operator | orch, reports (was orch) | orch, reports (was held) |
| `scope-note` | operator | orch, reports (was operator) | orch, reports |
| `queue-move` | operator | orch, reports (was operator) | orch, reports |

No other cell moves.
At `full` only `set-autonomy`, `profile-or-project` and `end-review` stay with the operator.
Every row that stays `operator` at `halts` falls under one of the operator's five kinds:

- scope: `cancel`;
- new directions: `task-from-note`, `release-draft`, `darn-from-triage`, `darn-from-note`, `motif-from-note`, `note-remove-merge`, `tidy-remove-note`, `project-or-wide`, `profile-triage-keys`, `set-triage-keys`, `intake-by-orch` and `other-hub`;
- hub config: `set-autonomy`, `profile-or-project`, `set-hub-wide-key`, `end-review` and `adopt`, which moves the machine that owns runs;
- heddle: `heddle-rule`;
- deploy: `deploy`.

The orch role says that the operator's approval of a note covers making its task and releasing it.
Filing a follow-up note is `scope-note`, now the orch's.

`held` stays a verdict only an override, an unread level or an unread override place gives `accept-held` (D8, D9).
Its four readers keep their meaning under it:
the refusal in `internal/loomcli/circling.go`, the operator-only check of `internal/sheddriver`, the hold in `internal/arbiterstop` and the Bouncer's hard-cap operator-alone mark.
The Bouncer's spent-budget escalation stops reading it, as below.
The refusal in `internal/loomcli/circling.go` names one of three ways forward, and never a change of level:
under a read level with every override place read, the `accept-held` override that set `held`;
under a read level with an unread override place, that place and its fix, as D9 names it;
under an unread level, the cause of the failed read and the fix of the beam.autonomy value, as the reading of `acceptHeld` in `internal/loomcli/circling.go` already names.

The Bouncer's escalation over an open BLOCKING finding gets a row of its own, `blocking-escalate`:
"hand a round past its spent budget with an open BLOCKING finding, a red gate or an unreadable input to the run's parent instead of accepting it".
It reads `none`, `none`, `lym`, with `lym` when the level did not read.

The one `FullAutonomy` hook the wiring in `internal/loomcli` gives the Bouncer splits in two, each asking its own row:

- The spent-budget escalation, `blockingEscalates` (`internal/shedadapters/bouncer.go:1624-1628`), asks `blocking-escalate`, no longer `accept-held`.
  So the Bouncer escalates at `full` as it does today, and the orch then settles the accept.
- The hard-cap operator-alone mark, `awaitsOperator` (`internal/shedadapters/bouncer.go:1771-1794`), asks `accept-held` and marks the round only where `accept-held` reads `held`.
  `arbiterstop.AwaitsOperator` (`internal/arbiterstop/extraround.go:41-47`) and `internal/sheddriver/drive.go:822` read that mark.
  At `full` with no override the round therefore goes to the orch, not to the operator alone.

`ExtraRoundOpen` in `internal/arbiterstop/extraround.go` stops reading the operator-alone mark (`extraround.go:27`), so `hard-cap-extend`'s `lym` cell at `full` still acts.
It opens the extra round on a round at or past the perch's hard cap with an open BLOCKING finding, every input read and no grant yet.
The Bouncer records in the escalation record that the round is at or past the hard cap, beside the operator-alone mark, as `awaitsOperator` already reads it (`bouncer.go:1779`).
`AwaitsOperator` keeps its rule: the round goes to the operator alone only while the mark is set and the extra round is closed.

Rationale: the operator decided that at `halts` the orch settles every run-level call, an accept over an open BLOCKING finding included, and that `full`'s held accept moves to the orch.
A queue move orders work the operator already released, and a scope note files a note while the run keeps its scope: both are run-level calls.
The Bouncer's escalation hung on `accept-held` reading `held`.
A row of its own keeps lym from accepting over BLOCKING at `full` once the orch takes the accept.
The hard-cap mark routes a round to the operator alone, which is the accept's taker, so it follows `accept-held`.

### D3 — What the orch reports of what it settles

These rows gain `reports`: `resume`, `design-question`, `accept-held`, `scope-note` and `queue-move`.
They join the rows that already carry it.
For a reporting cell the orch writes one pane line once the step is taken: the step, its entry and its why, as `contracts/orchrole/orch-role.md` already says.
That holds at `halts` and at `full` alike.
A report line never opens with `[operator]`.
It is never posted to Slack as a post of its own, and reaches Slack only inside a reply's final text, as D5's Bound states.

Rationale: an operator at the machine sees the pane, and an operator who comes back reads the same lines.

### D7 — Each row says what enforces it

Each row of the table declares its enforcement:

- `code`: production Go outside `internal/stopclass` asks `stopclass.Decide` for the row, directly or through a value it maps to the row, and acts on the verdict of every one of its cells.
- `text`: the orch or an agent honours the cell by reading the table.
  The row names the shipped file whose rule points it at the table, such as `contracts/orchrole/orch-role.md`, `internal/heddleengine/board-policy.md` or an autonomy stencil.

A row is `code` when Go acts on every one of its cells.
A row with any cell the orch or the operator takes on judgment is `text`, naming its file.
That covers a row whose cells the orch takes through generic verbs such as board writes or `lym config`.
It also covers a mixed row:
`darn-from-triage` and `tidy-remove-note` have a `lym` cell Go acts on (`internal/dobbyengine/triage.go:86`, `internal/dobbyengine/tidy.go:343`) and `operator` cells the role text holds;
`motif-from-note` has a `lym` cell the triage agent's prompt carries (`internal/dobbyengine/triageagent.go:77`) and `operator` cells the role text holds.
A row whose text also binds the orch's own steps through role text is `text`, naming its file, even when Go acts on its `lym` cells.
`slack-operator-only` is such a row, naming `contracts/orchrole/orch-role.md`:
the role text alone holds the orch's own posts to knock-offs (D5),
and the turn-end hook still asks `Decide` for its `lym` cells (`internal/slackcli/wiring.go:154-155`).
`resume` and `design-question`, which `rowOf` in `internal/autonomyengine/item.go` references, are `text` too, since the orch takes them on judgment.
The `lym` cells of a `text` row are still asked of `Decide`.
Code cannot tell the operator's word from the orch's own call, so a verb cannot refuse such a step.
`lym beam autonomy`, the overview block and the Bolt page show the field as a column, naming the file for `text`.

The test reads a `code` row as held when production Go outside `internal/stopclass` and `internal/beamcli`'s table renderer references the row's constant.
The reference scan holds `code` rows only.
A `text` row is held when the file it names exists.
Bound: a reference is not proof the site asks `Decide`; review holds that.

Rationale: the entry asks that every cell be enforced by `stopclass.Decide` or say it is text only and name the text.
Enforcing the operator's word in code needs an identity check lym does not have.

### D8 — Cell overrides in config

The operator overrides a cell with `beam.autonomy_cells.<action>@<level>: <verdict>`, `<action>` a row id and `<level>` one of `off`, `halts` and `full`,
as in `lym config beam --set autonomy_cells.accept-held@full=held`.
The key is new to the beam module's template, an empty map, declared as a per-name map in the module's `ConfigSpec` and classified Guard.
Each cell is one dot-free name under it holding a scalar, a shape `configengine` already carries:
`splitPerNameKey` in `internal/yamlengine` takes a dot-free name under a per-name map (`internal/yamlengine/set.go:560-568`),
and `configengine.templateValueAt` judges a name under a per-name map holding no template entry as a scalar (`internal/configengine/layers.go:543-545`).
A two-level key `<action>.<level>` would be unknown to `lym config beam --set`:
`splitPerNameEntryKey` needs a template entry holding the rest of the key (`set.go:610-626`), and such an entry would itself read as an override.
The env module declares `vars` as a per-name map of scalars with an empty template entry
(`internal/envconfig/template.yaml:5`, `internal/envconfig/config.go:51-52`),
and its set, prune and check run through the same `yamlengine` and `configengine` paths.
The `autonomy_cells` map takes the same shape in the beam module, and the D8 `internal/configcli` acceptance criterion's `lym config beam --set` covers it.
Unverified here: no prune or check test over `env.vars` was read; the evidence is that the key ships and loads.
Guard closes it to the local override layer, so `lym config beam --layer local` refuses it.
It is no per-task key: `beamsetting.TaskKeys` does not list it, and it has a lookup of its own.
`beamsetting` gains a key constant for it.
`configChangeNotice` in `internal/landingshed/finalize.go` leaves out a beam key that equals that constant or opens with it followed by a dot,
so a task branch's change to it is never named in the landing notice.
`configengine.ChangedKeys` reports leaf keys such as `autonomy_cells.accept-held@full` (`internal/configengine/changedkeys.go:92-103`),
and the exact match over `unnamedBeamKeys` (`finalize.go:950`) covers only scalar keys.

Resolution is per cell, at call time, nearest place first, over the places the per-task chain in `internal/dobbyengine/tasksetting.go` passes through.
It reads only the tracked beam.yaml of each beam on the chain whose worktree is on this machine, then the prime's Bolt beam.yaml.
It never reads a task worktree's files, a board entry's `run_settings` or a local or machine layer.
A board write or a run profile holding the key is refused.
A cell no place sets keeps its table verdict.
A place whose file does not read or parse is unread.
So is a beam on the chain whose worktree is not on this machine, which the chain passes over (`internal/dobbyengine/tasksetting.go:54-56`).
D9 says what a cell answers while a place is unread.

The code marks, per row and column, the verdicts a cell may be overridden to.
Narrowest first, an overridable cell's verdicts run `held`, `operator`, `orch`.

- A row whose every cell is `operator`, `orch` or `held` may take `operator` or `orch` in any column.
  `accept-held` also takes `held` at `full` alone.
  There `blocking-escalate` and `held-round-hold` read `lym`, so the Bouncer escalates the round and lym holds a run the round leaves with no pass.
  At `off` and `halts` both read `none`, so a `held` cell there would leave lym's automatic and budget accepts passing the round,
  and at the hard cap the run with no pass and no hold.
  An `orch` override keeps the row's `reports` flag.
- `set-autonomy`, `profile-or-project` and `end-review` take no override.
  `set-autonomy`'s text names `beam.autonomy_cells` beside the level key.
- A row with a `lym`, `none` or `setting` cell takes no override, `blocking-escalate` included:
  its cells drive lym's own machinery, and a setting cell has its own key.

`lym config beam --set` refuses an override outside that set, naming the allowed verdicts as its way forward.
So does the config check on a file holding one.
The lookup reads a refused cell as unset, logs a warning, and `lym beam autonomy` shows it as refused with the same way forward.

Bound: an override can move a cell only between the verdicts its row allows at that column.
It can never give the orch the level, the level's guards or the end of a review.
It can never let lym's machinery act where the table gives it nothing.
A `held` override narrows only at `full`, where the Bouncer and the hold both act on it.
A run's agents cannot set one through their own worktree, since task worktree files are never read.
The prime's Bolt file refuses a task session's write: a write there goes through the default layer, which `refuseHubWrite` guards (`internal/configcli/configcli.go:270-280`, `internal/configcli/hubwide.go:67-79`).
A beam's tracked beam.yaml takes a worktree-layer write from any session that reaches the worktree, since that layer runs no such guard (`configcli.go:288-293`).
So `internal/configcli` refuses a worktree-layer `--set` or `--unset` of `beam.autonomy_cells` from a task strand,
one whose name carries a slug (`agentname.TaskSlug`) and is no orch strand (`creelengine.IsOrchStrand`).
Its way forward: the operator or the beam's orch runs the write in the beam's worktree.
A beam's orch passes, though its name carries the beam's slug (`internal/slackengine/outbound.go:243-245`).
Like the hub-wide guard, the refusal reads the strand name the caller passes and guards a mistaken write, not a determined agent:
a hand edit of the file is not refused.
Any other `lym config beam` write in the prime or a beam worktree is taken whoever runs it.
Only the `set-autonomy` row, which is `text`, keeps the orch from writing the key there.
Each such write is a commit of the Bolt or beam file, carrying its `--why`.

Rationale: the operator asked for a per-cell override in beam.yaml, with the code marking what may be overridden.
Per-cell resolution lets a beam change one cell and still inherit the rest.
A task worktree's beam.yaml is a copy of its parent's from the fork, so reading it would freeze cells in running tasks and let a run widen its own calls.

### D9 — Every caller gets the resolved cell

`stopclass.Decide` answers the resolved cell: it takes the overrides the caller read with the level, and whether any override place was unread, and applies them before the column.
No caller asks the shipped cell and applies an override itself.
The overrides are read at the same call as the level.
The autonomy module, `internal/orchroute`, `internal/loomcli`, `internal/sheddriver`, `internal/arbiterstop` and the dobby's sites all get the resolved verdict.
The forward-file stencils the module fills therefore carry it too.

Each row's unread field becomes a verdict, the answer when the level did not read, and no override applies then.
Every row keeps the answer its unread level gives it today, and `accept-held`'s is `held`.

When the level reads but a place on the chain is unread, as D8 defines it, each overridable cell answers the narrowest verdict an override may give it at that column.
It never answers the shipped cell alone, and `lym beam autonomy` shows the place as unread with its way forward:
fix the file the read error names, or make the absent beam's worktree on this machine, as `AccountBeamAbsentError` already says (`internal/dobbyengine/tasksetting.go:74-83`).
So `accept-held` answers `held` at `full` and `operator` at `off` and `halts`, and every other overridable cell answers `operator`.
A cell closed to overrides keeps its shipped verdict.

Bound: an unread level answers each row's unread verdict, and `accept-held` stays refused when the level did not read.
An unread override place answers each overridable cell's narrowest allowed verdict, so a narrowing override in a file that does not read, or in a beam absent from this machine, is never lost.
A refused override reads as unset and keeps the shipped cell.

Rationale: PATTERN-autonomy-table puts the answer in one place, and a caller that applied overrides itself would be a second copy.
An unread level column stops naming the most restrictive answer once `accept-held` reads `orch` at `full`, so the row names the verdict directly.

### D10 — Prose names rows, never levels

Each rule in `contracts/orchrole/` or `internal/heddleengine/board-policy.md` that leaves a step to the operator names the table row by id, such as `queue-move`.
It no longer names the levels it holds at.
The role's table section says: look the row up in `lym beam autonomy`, and act on its cell at the level printed.
The autonomy stencils say the same where they speak of a cell.
The role text stays the same at every level and under every override.
An override therefore reaches the orch at its next read of `lym beam autonomy`.
The `[operator]` opener stays only on knock-off lines, as D5 defines them.
The "Reaching Slack" section of `contracts/orchrole/orch-role.md` drops "open that turn's reply with it" and keeps the `lym creel post`.

Rationale: a row id ties the prose to the resolved cell with no copy of it, and keeps the prompt the same at every level.

### D11 — The resolved overview

`lym beam autonomy` prints the resolved table of the worktree it runs in.
Its columns are the row id, the action, `off`, `halts`, `full` and the enforcement.
An overridden cell reads its verdict and the place that set it, a refused override reads as D8 says, and an unread place reads as D9 says.
The JSON output carries the same per cell: verdict, shipped verdict, and the source place or the unread place.
`stopclass.RenderActions` takes the resolved cells and the enforcement.
With no overrides it renders the shipped table, which is the block between the `lym:autonomy-table` markers in `docs/overview.md`.

The readable page is `AUTONOMY.md` (new) in the Bolt checkout.
It shows the root's resolved table, and the README's hub settings table links it from the Autonomy cell.
A beam's own overrides show in `lym beam autonomy` run in that beam.
`hubgeom.BoardSettingKeys` lists `beam.autonomy_cells`, so a `lym config beam` write in the prime re-renders the page.
A hand edit of the Bolt file shows at the next board write.

Rationale: the operator asked for the resolved table with each override and its layer, in the CLI and as a page they can open.
The board render already re-renders on a write to a key it shows.

### D12 — Glossary lines

`internal/heddleengine/glossary.md` changes these lines, and `internal/heddleengine/glossary-core.md` changes those of them it carries:

- **halts**: autonomy's middle level, beam.autonomy `halts`, for an operator at the machine: the orch settles every run-level call, reports the ones the table marks in the pane, and asks the operator in chat only about scope, new directions, hub config, heddle and deploy. Never: on, true.
- **full autonomy**: autonomy's highest level, `beam.autonomy: full`, for an operator who is away: the orch decides all it can, and only a knock-off, its reminders or a reply to the operator's own message reaches them, on Slack; "full auto" and "auto full" are fine. Never: unattended mode, overnight mode, autopilot.
- **knock-off**: an item that waits for the operator, however long, holding only itself; posted to Slack when the slack button is on, as a line opening `[operator]` and its kind. Never: severe halt, critical halt, blocker.
- **cell override** (new): an operator's `beam.autonomy_cells` value that changes one cell of the settlement table, within the verdicts the code allows for that row. Never: rule override, policy.

Rationale: the design changes what `halts`, full autonomy and a knock-off mean, and adds the cell override.

### Added after Discussion (parent, 2026-12-11): Drop the slack-operator-only narrowing

Decision: Operator in chat, 2026-12-11, after the relay refused an orch's mail to SLACK at full: remove the rule. Drop the slack-operator-only row from internal/stopclass and every read of it (internal/slackcli/wiring.go's orchAutonomous and the relay's refusal), so Slack posting is the same at every level as it is at off today: an orch's mail for SLACK is posted, and each turn's final reply goes to the channel while the presence is slack. Drop D5's narrowing and its PATTERN, orch-role, stencil and glossary text: the full-autonomy glossary line loses 'only a knock-off, its reminders or a reply to the operator's own message reaches them, on Slack'. Knock-offs and their reminders keep their own posting and mention unchanged.

Rationale: The operator asked the orch to write something to Slack and the narrowing refused it; the operator then ordered the rule removed. This run already rewrites the row and its Slack wiring, so removing it here avoids a second run over the same files.

## Constraints

- PATTERN-autonomy-table: the table stays the one answer.
  This design adds overrides that `stopclass` resolves, and the overviews render the resolved table, as `## PATTERN changes` states.
- PATTERN-autonomy-module wins over one line of the entry.
  The entry says the orch's role and stencils render their autonomy lines from the resolved table.
  Rendering resolved cells into the role would make the prompt vary by level and go stale on an override, against that PATTERN.
  D10 meets the entry's purpose, an override reaching the orch, with prose that names rows.
- PATTERN-landing: a pull request's review ends only on the operator's word whatever the autonomy, so `end-review` takes no override (D8).
- PATTERN-config-layers:
  - The override key goes through `configengine`'s layers and is classified in the beam module's `ConfigSpec`.
  - The PATTERN background lists it beside the per-task beam settings, read from beam and prime files only.
  - beam is a per-worktree module, so the run may change its template and code.
  - Setting a hub's own override in its Bolt beam.yaml is the operator's act from the prime, never the run's.
- PATTERN-refusal-way-forward: each new refusal names its way forward (D2, D8).
- PATTERN-sole-parsers: three readers parse the `[operator] <kind> <slug>` opener today:
  `creelengine.openingSlug` (`internal/creelengine/slackpost.go:110-122`), `slackengine.knockOffHeader` (`internal/slackengine/knockoffmention.go:43-61`) and the digest in `internal/reportengine`.
  D6 makes the widened reader one exported parser in `internal/creelengine`, which the other two call.
- Commit 4b3bfd58d already files raddle's tasks released.
  The entry's "the operator still releases raddle's tasks" describes the code before it, so D2 adds no row for it.

## Auto-mode assumptions

- D2's choice of cells that move at `halts`, and the kind each kept row falls under, are mine.
- D3's set of reporting rows is mine.
- D5 applies the narrowing at `halts` and `full` only and keeps `off` as it is, since the `slack-operator-only` row gives nothing at `off`.
- D6 uses the thread and the existing header rather than an answer id.
- The operator reviewed the Sketch on 2026-12-11 and decided three changes:
  the relay refuses an orch strand's post that is neither a knock-off nor the hook's marked reply (D5);
  the dobby records and reminds of every knock-off, the orch's and `held`, `split ready` and `merge ready` included (D4);
  the relay reads the thread of every open knock-off until it ends, past 24 hours (D6).
- D8 takes the override key from the entry's example, joining the row id and the level into one name so `configengine` carries it.
  It reads the key per cell from beam and prime files only, and classifies it Guard.
- D8 allows `held` on `accept-held` at `full` only, where lym's machinery acts on it.
- D11 puts the readable page in `AUTONOMY.md` in Bolt, linked from the README, rather than a README section.

## Open risks

- Commit b9333ae2c on main edits `internal/loomcli/circling.go` and `contracts/orchrole/role-run-calls.md`, which D1 and D2 change.
  The run's merge of its parent meets it; there is no conflict of design.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - F2 (class decision, severity LOW, open in rounds 2)
  - override-check-runs-on-write-only (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1, D10: Review: `contracts/orchrole/`, `internal/heddleengine/board-policy.md` and `contracts/stencils/autonomy/` hold no step where the orch sets beam.autonomy, and no rule that names `off`, `halts` or `full` for a step the table covers.
  Each such rule names its row id.
- D1: Review: no production Go picks a level from presence or changes a level's meaning.
  The reinterpretation renames that keep a level's meaning stay.
- D2, D3, D8, D9: one broad tier0 table test in `internal/stopclass` pins:
  - the moved cells, the `blocking-escalate` row and the `reports` flags of D2 and D3;
  - each row's unread verdict, `accept-held`'s being `held`;
  - that an allowed override changes the answer of `stopclass.Decide`, and that a disallowed one is refused and leaves the shipped cell;
  - that `accept-held` takes `held` at `full`, and that a `held` override at `halts` is refused and leaves the shipped cell;
  - that a row closed to overrides refuses every override, and that an unread level ignores overrides;
  - that a level that reads with an unread override place answers each overridable cell's narrowest allowed verdict.
- D7: a tier0 test in `internal/stopclass` fails on a row with no enforcement and on a `code` row whose constant no production Go outside the package and the renderer references.
  It also fails on a `text` row whose named file does not exist.
- D8: a tier0 test in `internal/dobbyengine`, beside `internal/dobbyengine/tasksetting_test.go`, resolves a cell set in a beam's beam.yaml and another in the prime's Bolt beam.yaml; it runs at tier1 only if it needs a real hub.
  It expects the nearest place to win per cell, with its source named.
  It expects a task worktree's file to be ignored, and a `run_settings` value and a local-layer value of the key to be refused.
  It expects a beam absent from this machine, and a place whose file does not parse, to be reported unread.
- D8: one broad test in `internal/configcli`, at the tier of its existing refusal tests, reaches both refusals of an override outside a row's allowed verdicts:
  the `lym config beam --set` and the config check of a file holding one.
  It expects each to name the allowed verdicts as its way forward.
  It also expects a worktree-layer set of the key from a task strand refused, naming the operator or the beam's orch as the way forward, and the same set from a beam's orch taken.
- D2, D9: the existing circling accept flow test, tier1 in `internal/loomcli`, expects an accept over an open BLOCKING finding at `full` to pass.
  It expects the accept refused under an override setting `accept-held` to `held` at `full`, with a way forward naming the override.
  It expects the accept refused when the level did not read, with a way forward naming the cause of the failed read and the fix of the beam.autonomy value.
  It expects the accept refused at `full` under an override place that does not parse, with a way forward naming that place and its fix.
- D2: the Bouncer's flow test at the tier it has today expects a round past its spent budget with an open BLOCKING finding at `full` to escalate, not be accepted by lym.
  It expects a hard-cap round with an open BLOCKING finding at `full` not to be marked as the operator's alone, and the arbiter's extra round still to open for it.
- D11: `TestOverviewAutonomyTable_MatchesTheRenderer` in `internal/beamcli` holds the shipped block with its new columns.
  A tier0 test of `lym beam autonomy`'s JSON expects an overridden cell to carry its verdict, its shipped verdict and its source.
- D11: a board render test in `internal/boardengine` expects `AUTONOMY.md` with an overridden cell and its source, and the README's link to it.
  It expects a `lym config beam` write of `autonomy_cells` in the prime to re-render `AUTONOMY.md`.
- D12: Review: `internal/heddleengine/glossary.md` and `internal/heddleengine/glossary-core.md` carry D12's lines.
- D11: Review: `docs/overview.md`'s Autonomy section describes overrides, the enforcement column and the Bolt page.

## PATTERN changes

- `PATTERN-autonomy-table` — changes: Deciding what an autonomy level lets lym or the orch do without the operator: only `stopclass`'s settlement table and the cell overrides it allows; Go asks the resolved cell, the overviews render it, the orch reads it through `lym beam autonomy`. (test)

## Rulings

<!-- lym:ruling arbiter-r1-d8bb06 -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 1 at Code-Bouncer of run autonomy-cells-overrides: Keep as built. D8's config check is the post-write stack check (CheckResult), which also refuses a write over a file holding a disallowed override. A hand edit is read as unset, with a warning, and shown as refused. No stand-alone check verb is added.
<!-- /lym:ruling arbiter-r1-d8bb06 -->

<!-- lym:ruling arbiter-r1-8bd3c6 -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run autonomy-cells-overrides: Accept the gap. An off-board head cannot be told from a task worktree, whose files D8 never reads, so it stays unread. A beam's own beam.yaml is read through its board entry by TaskSettingChainFromBoard.
<!-- /lym:ruling arbiter-r1-8bd3c6 -->

<!-- lym:ruling parent-a24249 -->
- Ruled by parent on 2026-12-11, on finding F2: Accept the gap: the cell check runs on writes only, as the plan's Shared Decisions state, and the lookup reads a refused cell as unset with a warning; no read-only check path.
<!-- /lym:ruling parent-a24249 -->

<!-- lym:ruling parent-5be984 -->
- Ruled by parent on 2026-12-11, on finding F3: Accept the gap: a beam is a board project entry in the normal flow and TaskSettingChainFromBoard reads its file; no beam marker in parentOfChain.
<!-- /lym:ruling parent-5be984 -->

<!-- lym:ruling arbiter-r2-188e1c -->
- Ruled by arbiter on 2026-12-11, on finding F1, at round 2 at Code-Bouncer of run autonomy-cells-overrides: Accept the gap. The autonomy-cell check refuses a disallowed override on a write. A hand edit is read as unset with a warning and shown as refused. No read-only check path is added.
<!-- /lym:ruling arbiter-r2-188e1c -->

<!-- lym:ruling arbiter-r2-32e616 -->
- Ruled by arbiter on 2026-12-11, on finding F2, at round 2 at Code-Bouncer of run autonomy-cells-overrides: Accept the gap. A beam's own beam.yaml is read through its board entry by TaskSettingChainFromBoard. parentOfChain gets no beam marker for an off-board head.
<!-- /lym:ruling arbiter-r2-32e616 -->

<!-- lym:ruling parent-465638 -->
- Ruled by parent on 2026-12-11, on finding F1: Same gap as round 1's F2, accepted: the cell check runs on writes only.
<!-- /lym:ruling parent-465638 -->

<!-- lym:ruling parent-d2734f -->
- Ruled by parent on 2026-12-11, on finding F2: Same gap as round 1's F3, accepted: no beam marker in parentOfChain.
<!-- /lym:ruling parent-d2734f -->
