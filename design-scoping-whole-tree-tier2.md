# Entry scoping accepts a whole-tree tier2 call that the gate refuses a run agent

`scoping-whole-tree-tier2` · Task · enhancement, board, gate, darn

Depends on: [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md), [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md), [`all-hubs-view`](design-all-hubs-view.md), [`dobby-recurring-tasks`](design-dobby-recurring-tasks.md), [`farm-two-machine-builds`](design-farm-two-machine-builds.md), [`gate-runs-view`](design-gate-runs-view.md), [`dependency-await-board-lock`](design-dependency-await-board-lock.md), [`scoped-gates-miss-breaks`](design-scoped-gates-miss-breaks.md), [`farm-tier1-cmd-lym-oom`](design-farm-tier1-cmd-lym-oom.md), [`followup-slug-over-limit`](design-followup-slug-over-limit.md)

Imported from [issue #455](https://github.com/Knatte18/loomyard/issues/455).

**What happened.** A task's Method asked the darn writer to run `lym gate test --tier 2 --host farm ./...` three times.
The gate refuses a run agent's tier2 call that names no package, so the Method could not run as written.
The parent replaced it with reading other runs' records, "which cost a wait of more than eleven hours for a single qualifying run."

**Why it is abnormal.** The task was scoped and started with a step its own agents are never allowed to take.

**What to do.** Check at entry scoping for whole-tree tmux-tier calls asked of a run agent, and refuse or reroute them there.

Provenance: farm-tier2-after-throttle/Darn-Write.md
