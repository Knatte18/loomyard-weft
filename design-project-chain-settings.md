# Per-task settings inherited up the board's project chain, with a plain project's run_settings

`project-chain-settings` · Task · feature, cwd, dobby, batten, board, pattern · draft

Decision record: [Sketch](decision-project-chain-settings.md)

Depends on: [`entry-account-field`](design-entry-account-field.md), [`account-rows-at-launch`](design-account-rows-at-launch.md), [`usage-limit-wait`](design-usage-limit-wait.md), [`dobby-tick-judges-all-runs`](design-dobby-tick-judges-all-runs.md)

Filed from the Sketch `board-entry-claude-account`.

Takes: entry-account-field's Task.Account; account-rows-at-launch's beam.account key, LookupAccount and EngineWorktree fill; hubgeom.TaskSettingChain (tasksetting.go) and its callers in hubgeom, battencli, beamcli, loomcli and reedcli; dobbyengine.LookupPlanAhead's run_settings read and its caller battencli/dobbyreads.go; boardengine's checkProjectFields, which refuses run_settings on a project today; dobby-tick-judges-all-runs' one board read per tick.
Delivers: D2 whole: TaskSettingChain built from the board's project links, nearest first: the entry, its project and up to the root, then P0; a task's worktree files on this machine first for every per-task key but beam.account, then the entry's run_settings beam.<key> or its account field for beam.account; a beam, open or done, read from its worktree files when on this machine and passed over otherwise, never from its entry; for beam.account a beam absent on this machine stops resolution with an error naming the beam and the ways forward where a value is applied (worktree creation and a launch), while a read-only engine build and --text show it unresolved and go on; P0 from the prime's files; the template when no place sets it; a slug the board lacks keeps the ParentOf walk; a project-link loop ends at P0; a moved task reads its new project's chain while ParentOf keeps its landing parent; LookupPlanAhead loses its run_settings read; one board read per chain, never per key; a plain project's run_settings take only beamsetting.TaskKeys' keys and refuse any other naming them; checkTaskSetting wherever read. The PATTERN change of PATTERN-config-layers, and D12's clause that its background describes the project chain and drops 'No board field carries a per-task beam setting'.
Exports: The board-chain TaskSettingChain and its resolved source place, which account-at-worktree-create resolves through and account-board-column-docs renders in --text.

The part changes these packages:

- internal/hubgeom (about 450 changed lines)
- internal/dobbyengine (about 200 changed lines)
- internal/battencli (about 20 changed lines)
- internal/boardengine (about 100 changed lines)
- internal/boardcli (about 160 changed lines)
- pattern (about 40 changed lines)
