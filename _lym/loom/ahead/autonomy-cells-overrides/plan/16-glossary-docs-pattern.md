# Card 16 — glossary-docs-pattern

**Edit:**
- `internal/heddleengine/glossary.md`
- `internal/heddleengine/glossary-core.md`
- `docs/overview.md`
- `pattern/PATTERN-autonomy-table.md`
- `pattern/PATTERN-config-layers.md`
- `PATTERN.md`

**After:**
- `5-drop-slack-operator-only`
- `14-autonomy-page`
- `15-prose-names-rows`

**Intent:**
The glossary, the overview's Autonomy section and the PATTERN text describe the moved cells, the overrides and the resolved table.

Glossary (D12, with the "Added after Discussion" entry).
`glossary.md` replaces its **halts**, **full autonomy** and **knock-off** lines with D12's text, and adds D12's **cell override** line after **settlement table**.
The **full autonomy** line loses "only a knock-off, its reminders or a reply to the operator's own message reaches them, on Slack", as the decision record's added entry asks; the other three lines are D12's word for word:
- **halts**: autonomy's middle level, beam.autonomy `halts`, for an operator at the machine: the orch settles every run-level call, reports the ones the table marks in the pane, and asks the operator in chat only about scope, new directions, hub config, heddle and deploy. Never: on, true.
- **full autonomy**: autonomy's highest level, `beam.autonomy: full`, for an operator who is away: the orch decides all it can; "full auto" and "auto full" are fine. Never: unattended mode, overnight mode, autopilot.
- **knock-off**: an item that waits for the operator, however long, holding only itself; posted to Slack when the slack button is on, as a line opening `[operator]` and its kind. Never: severe halt, critical halt, blocker.
- **cell override**: an operator's `beam.autonomy_cells` value that changes one cell of the settlement table, within the verdicts the code allows for that row. Never: rule override, policy.
`glossary-core.md` carries only **knock-off** of them, and takes its new line.

`docs/overview.md`'s Autonomy section (D1, D11).
Its first paragraph says the levels mean presence, `halts` for an operator at the machine and `full` for one who is away, and that only the operator sets the level or an override; its sentence "the table gives the orch no level change" stays.
A new paragraph describes overrides: the key and an example, the places read per cell nearest first, the allowed verdicts per row, the refusals, an unread place answering the narrowest verdict, and that a run's agents cannot set one.
The paragraph above the table block says the table is resolved, names the enforcement column, `code` or the shipped file a `text` row names, and links the Bolt page `AUTONOMY.md`.
Two sentences that say a role rule names levels are reworded: "A role rule that leaves a step to the operator names the levels it holds at, and at `full` gives way to the table." and "and each of its rules that leaves a step to the operator names the levels it holds at."
They say a role rule that leaves a step to the operator names the table row by id and points at `lym beam autonomy`, and the prompt stays the same at every level and under every override.
The README's Settings description near line 538 says the root's Autonomy cell links `AUTONOMY.md`.
The sentence near line 2362 that says at `full` "only a knock-off, a stop that waits for the operator, reaches them" drops that clause, matching the glossary's **full autonomy** line, since the orch's own posts and replies reach Slack at every level once card 5 drops the narrowing.

PATTERN.
`PATTERN.md`'s `PATTERN-autonomy-table` line becomes the declared text:

```markdown
- `PATTERN-autonomy-table` — Deciding what an autonomy level lets lym or the orch do without the operator: only `stopclass`'s settlement table and the cell overrides it allows; Go asks the resolved cell, the overviews render it, the orch reads it through `lym beam autonomy`. (test) — [background](pattern/PATTERN-autonomy-table.md)
```

`pattern/PATTERN-autonomy-table.md` says: one table answers, with the overrides `stopclass` resolves and allows per row; `Decide` takes the reading and no caller applies an override itself; the overview block, `lym beam autonomy` and `AUTONOMY.md` render the resolved table with each row's enforcement, held by `TestOverviewAutonomyTable_MatchesTheRenderer` and `TestAutonomyLevels_ComparedOnlyInStopclass`;
its sentence that `beamcli`'s table renderer names each config key in full names `hubgeom`'s key map, which `lym beam autonomy` and `AUTONOMY.md` share;
and its section on prose says a rule that leaves a step to the operator names the row by id and points at `lym beam autonomy`, never the levels it holds at, so the prompt stays the same at every level (the Constraints' reading of PATTERN-autonomy-module).
`pattern/PATTERN-config-layers.md` lists `beam.autonomy_cells` beside the per-task beam settings: read per cell by `dobbyengine`'s own lookup from beam and prime files only, never a task worktree's file, `run_settings` or a local or machine layer.
The new line grows `PATTERN.md` by about 35 bytes, inside its headroom, and its rule text stays under the entry cap.
This card changes prose a review holds (D11, D12 acceptance), so it adds no test.

**ImpactSummary:** glossary, overview, README and PATTERN prose describe the moved cells, overrides and resolved table; no Go code or test changes.
