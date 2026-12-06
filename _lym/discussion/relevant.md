# Relevant files

- `contracts/orchrole/role-autonomy.md` — the orch's autonomy rules that move into the module, orch-role.md and stencils
- `contracts/orchrole/role-cold-agents.md` — what the piecer and triage agent hand on to the orch; removed
- `contracts/orchrole/orch-role.md` — the orch's role, whose pointers to the autonomy files change and which gains the module rule
- `internal/stopclass/actions.go` `Decide` — the action rows the new and changed rows join
- `pattern/PATTERN-autonomy-table.md` — the rule that only the table decides and that the text renders it
- `internal/dobbyengine/piecer.go` — the model cold agent the dobby starts under full autonomy
- `internal/dobbyengine/runnotice.go` — run notices the piecer takes or the orch gets
- `internal/creelcli/cli.go` `parentReceiver` — resolves a `--parent` post to the orch through orchroute
- `internal/orchroute/doc.go` — the walk rules that resolve the orch above a worktree, where the reroute joins
- `internal/orchcli/notify.go` — the notify paths that post halt, row and dobby lines to the orch
- `internal/creelengine/doc.go` — program senders and receivers, and the read-once rule
- `contracts/stencils/darn/darn-fragment-make-change-gated.md` — the writer's ask for measurement calls the answerer takes
