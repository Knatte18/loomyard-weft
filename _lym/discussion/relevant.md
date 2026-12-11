# Relevant files

- `internal/stopclass/actions.go` `actionRow`, `actionTable`, `Decide`, `RenderActions` — the settlement table whose cells move and which gains enforcement and overrides
- `internal/slackcli/hook.go` `replyHook` — the turn-end hook that posts replies by the operator marker today
- `contracts/orchrole/orch-role.md` — the orch role's table, knock-off, holding and Slack sections that move to row ids
- `contracts/orchrole/role-run-calls.md` — holds the step that drops a task to halts around a held accept
- `internal/heddleengine/board-policy.md` — board-policy prose naming levels for steps the table covers
- `internal/loomcli/circling.go` — refuses an accept at a held verdict
- `internal/beamcli/autonomytable.go` — prints `lym beam autonomy` and the overview rendering
- `internal/dobbyengine/tasksetting.go` — the per-task lookup the override resolution follows
- `internal/slackengine/inbound.go` — forwards the operator's Slack messages and threads to the orch
- `internal/creelengine/slackpost.go` — the knock-off openers the relay recognises
- `internal/hubgeom/beammodes.go` `BoardSettingKeys` — the keys whose writes re-render the board files
- `internal/heddleengine/glossary.md` — glossary lines D12 changes
- `pattern/PATTERN-autonomy-table.md` — the rule the overrides and row-id prose change
- `pattern/PATTERN-autonomy-module.md` — the same-prompt-at-every-level rule D10 keeps
- `pattern/PATTERN-config-layers.md` — the layers, categories and per-task lookup the override key joins
