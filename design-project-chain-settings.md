# Per-task settings up the board's project chain, the account row at worktree creation, and the board's account column and docs

`project-chain-settings` · Task · feature, cwd, dobby, batten, board, pattern, landing, docs, heddle · draft

Decision record: [Sketch](decision-project-chain-settings.md)

Depends on: [`claude-numbered-accounts`](design-claude-numbered-accounts.md), [`account-rows-at-launch`](design-account-rows-at-launch.md), [`usage-limit-wait`](design-usage-limit-wait.md), [`dobby-tick-judges-all-runs`](design-dobby-tick-judges-all-runs.md)

Filed from the Sketch `board-entry-claude-account`.

### Per-task settings up the board's project chain (D2)

Takes: claude-numbered-accounts' Task.Account; account-rows-at-launch's beam.account key, LookupAccount and EngineWorktree fill; hubgeom.TaskSettingChain (tasksetting.go) and its callers in hubgeom, battencli, beamcli, loomcli and reedcli; dobbyengine.LookupPlanAhead's run_settings read and its caller battencli/dobbyreads.go; boardengine's checkProjectFields, which refuses run_settings on a project today; dobby-tick-judges-all-runs' one board read per tick.
Delivers: D2 whole: TaskSettingChain built from the board's project links, nearest first: the entry, its project and up to the root, then P0; a task's worktree files on this machine first for every per-task key but beam.account, then the entry's run_settings beam.<key> or its account field for beam.account; a beam, open or done, read from its worktree files when on this machine and passed over otherwise, never from its entry; for beam.account a beam absent on this machine stops resolution with an error naming the beam and the ways forward where a value is applied (worktree creation and a launch), while a read-only engine build and --text show it unresolved and go on; P0 from the prime's files; the template when no place sets it; a slug the board lacks keeps the ParentOf walk; a project-link loop ends at P0; a moved task reads its new project's chain while ParentOf keeps its landing parent; LookupPlanAhead loses its run_settings read; one board read per chain, never per key; a plain project's run_settings take only beamsetting.TaskKeys' keys and refuse any other naming them; checkTaskSetting wherever read. The PATTERN change of PATTERN-config-layers, and D12's clause that its background describes the project chain and drops 'No board field carries a per-task beam setting'.
Exports: The board-chain TaskSettingChain and its resolved source place, which D5's creation side below resolves through and D11 below renders in --text.

### The account row at worktree creation (D5's creation side)

Takes: account-rows-at-launch's row resolution and removal steps; D2's board-chain lookup above, so an entry's own value reaches the row; battencli.PickWorktreeAccount (accountpick.go) and its callers battencli/wire.go and adoptcli/deps.go and foreground.go; the pair teardown's removal (pairteardown/teardown.go removeThrough).
Delivers: D5's creation side: where batten and adopt make a task worktree they resolve beam.account through D2's lookup and write the worktree's row, whatever the number of listed accounts, replacing battencli.PickWorktreeAccount (removed); an unregistered number, a missing directory or login, or a beam.account on an absent beam stops the run's Worktree-Create row with the ways forward instead of a Warn log; a rebuild of an existing pair keeps its row; a new worktree writes a fresh row from the entry's current value over a row its slug still holds; the pair's teardown drops its row. The added entry 'A worktree's account is machine-local and resolved anew on takeover': adopt on the machine that takes a worktree over resolves the entry's value afresh among that machine's registered numbers.
Exports: Nothing other tasks read.

### The board's account column and the docs (D11, D12)

Takes: claude-numbered-accounts' Task.Account; D2's board-chain lookup above with its source place; account-rows-at-launch's rows; hubgeom.BeamModes (beammodes.go) and boardengine's README render (render.go) and beam modes; boardcli's --text listing (text.go); docs/reference/claude-accounts.md; the glossary internal/heddleengine/glossary.md.
Delivers: D11 whole: the README's account column with each task's, note's and plain project's own value, the root row's prime value and each beam's own value under BeamModes' rule, a beam absent on the rendering machine showing none; lym board list --text shows D2's resolved value marked inherited when it comes from above, and for a task with a row on this machine the row's account when it differs from the resolved value or the row says auto. D12 but its PATTERN background clause, which D2's part above delivers: docs/reference/claude-accounts.md rewritten for numbered directories, the three values, inheritance up the project chain, the auto pick, the fixed-account wait and the limit rule, naming neither weights nor pins; the README's board fields name account; the glossary gains D12's account line.
Exports: Nothing other tasks read.

The task changes these packages:

- internal/hubgeom (about 550 changed lines)
- internal/dobbyengine (about 200 changed lines)
- internal/battencli (about 240 changed lines)
- internal/boardengine (about 300 changed lines)
- internal/boardcli (about 360 changed lines)
- internal/adoptcli (about 80 changed lines)
- internal/pairteardown (about 100 changed lines)
- internal/heddleengine (about 10 changed lines)
- pattern (about 40 changed lines)
- docs (about 120 changed lines)
- README.md (about 20 changed lines)
