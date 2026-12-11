# Move the halts and full cells, add cell overrides every Decide caller resolves, and show the resolved table

`autonomy-cells-overrides` · Task · feature, orch, config, dobby, loom, shed, arbiter, board, landing, drift, cwd, slack, heddle, stencil, pattern, docs · starting · Worktree-Create

Decision record: [Sketch](decision-autonomy-cells-overrides.md)

Depends on: [`autonomy-slack-knockoffs`](design-autonomy-slack-knockoffs.md)

Filed from the Sketch `autonomy-presence-levels`.

Takes: The record's D1, D2, D3, D7, D8, D9, D11 and D12 whole, and D10 but for the "Reaching Slack" step, which `autonomy-slack-knockoffs` built. It finds the `slack-operator-only` row's text already changed by that part and gives the row its D7 enforcement, `text` naming `contracts/orchrole/orch-role.md`, while `internal/slackcli/wiring.go` moves to the resolved cell like every other caller. Of D3 it builds the `reports` flags and the orch-role report rule; the rule that a report line reaches Slack only inside a reply rests on the hook and relay the earlier part built.
Delivers: The moved cells, the `blocking-escalate` row, the `reports` flags, a per-row unread verdict and enforcement field in `internal/stopclass`; per-cell overrides under `beam.autonomy_cells`, resolved per cell over the beam chain and the prime's Bolt file, refused outside each row's allowed verdicts and from a task strand's worktree-layer write; `stopclass.Decide` answering the resolved cell for every caller; the Bouncer's one `FullAutonomy` hook split into the spent-budget escalation asking `blocking-escalate` and the hard-cap operator-alone mark asking `accept-held`, with `ExtraRoundOpen` no longer reading the mark; the circling refusal naming an override, an unread place or an unread level, never a change of level; the resolved table in `lym beam autonomy` and its JSON, in the `docs/overview.md` block and in the Bolt page `AUTONOMY.md` the board render writes and the README links; orch role, board-policy and autonomy-stencil prose that names rows and drops every step where the orch changes the level; D12's glossary lines; and `PATTERN-autonomy-table`'s new text and background.
Exports: The one interface the plan fixes is the reading `stopclass.Decide` takes: the level, whether it read, the overrides read with it and whether an override place was unread; its production callers are every current `Decide` site in `internal/sheddriver`, `internal/arbiterstop`, `internal/slackcli`, `internal/loomcli`, `internal/driftengine`, `internal/dobbyengine`, `internal/shedarbiter`, `internal/orchroute`, `internal/autonomyengine`, `internal/loomengine` and `internal/boardengine`, all moved in this part. The per-cell resolver in `internal/dobbyengine` beside `LookupAutonomy`: production caller the `hubgeom.Autonomy*` readers, this part. The `beamsetting` key constant for `autonomy_cells`: production callers `dobbyengine.ConfigSpec`, `configChangeNotice` in `internal/landingshed` and `hubgeom.BoardSettingKeys`, this part. The `blocking-escalate` action and the two Bouncer hooks: set by the wiring in `internal/loomcli` and read by `internal/shedadapters`, this part. `stopclass.RenderActions` over resolved cells and the enforcement: production callers `internal/beamcli/autonomytable.go` and the `AUTONOMY.md` render in `internal/boardengine`, this part.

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
