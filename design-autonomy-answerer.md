# The answerer, level drops per item, and one orch prompt at every level

`autonomy-answerer` · Task · feature, dobby, shuttle, process, claude, codex, config, cwd, arbiter, docs, stencil, orch, heddle, pattern · starting · Worktree-Create

Decision record: [Sketch](decision-autonomy-answerer.md)

Depends on: [`autonomy-executors`](design-autonomy-executors.md)

Filed from the Sketch `autonomy-module`.

## Operator decision (2026-12-06)

The parts `autonomy-answerer` and `autonomy-orch-prompt` are merged into this one task, to save one run's fixed cost (D14 in the stored record).

## Work

Takes: autonomy-core's dispatch and D4 relay, and autonomy-executors' rows, executors and the Go and stencil seats of the level-bound rules.

- D11 whole: the answerer, a guarded cold agent that answers a run's question at full within the run's records, or hands it to the orch with its reason.
- D12 whole: a level change applies to the next item, the drain at off, and an answerer's verdict relayed only when `answerer-start` still gives lym.
- D5 but its release re-read clause: one orch prompt at every level; `role-autonomy.md`, `role-autonomy-levels.md` and `role-cold-agents.md` removed, their level-free rules moved into `orch-role.md` and their full-stamped triage rules into the triage agent's stencil.
- D13 whole, both PATTERN changes, and the overview's Autonomy prose.

Delivers: at full a run's question is answered by a guarded cold agent or handed on with its reason;
a level change applies to the next item;
the orch's prompt is the same at every level, and the docs, glossaries and PATTERN describe the autonomy module.

The stored record lists every package and its size, about 1,900 changed lines in all.
