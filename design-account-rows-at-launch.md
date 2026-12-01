# beam.account as a per-task setting, per-worktree account rows applied at every Claude launch, and lym claude account set and show

`account-rows-at-launch` · Task · feature, claude, shuttle, dobby, cwd, config · draft

Decision record: [Sketch](decision-account-rows-at-launch.md)

Depends on: [`claude-numbered-accounts`](design-claude-numbered-accounts.md)

Filed from the Sketch `board-entry-claude-account`.

Takes: claude-numbered-accounts' registered-number reader, login check and D8 pick; today's worktree chain, hubgeom.TaskSettingChain, and dobbyengine's lookups in tasksetting.go, which project-chain-settings later rebuilds on the board's project chain; hubgeom.EngineWorktree and the shuttleengine.Worktree struct (internal/shuttleengine/worktree.go).
Delivers: D3 whole: beam.account joins beamsetting.TaskKeys with template value default, the prime's and each beam's beam.yaml carry it, the hub's default beam.yaml refuses it through DefaultDenied, checkTaskSetting takes default, auto or a positive integer (YAML integer or text) as text, and dobbyengine.LookupAccount reads it skipping a task's own worktree files, so until project-chain-settings lands a task's value comes from the beams above it and the prime's beam.yaml. D7 whole but its last sentence (claude-numbered-accounts): EngineWorktree fills the Worktree with the resolved beam.account and the place that set it, claudeengine never reads the board, only a launch writes a row or picks, default unsets CLAUDE_CONFIG_DIR and an env.vars CLAUDE_CONFIG_DIR no longer reaches a launch, <n> exports the expanded ~/.claude-account<n>, account.json records default or the number and a non-numeric recorded account reads as none. D5's account-file and launch side: the new rows key holding value and account, the worktrees map left and unread, a launch with no row resolving and writing it, every launch checking its row's number against the hub's list (fixed row on a dropped number refused naming lym claude account set and lym config claude --layer machine, auto row on a dropped number re-picked), a missing directory or login refusing the launch naming the directory (darwin: existence), no fallback; the keeper's PickAccount resolves the value and writes the row in place of today's pick, so today's creation call writes rows until account-at-worktree-create replaces that call; the transcript search reads the row's account (D4's row clause). D6 whole, replacing the beams pin. D9's engine side: SwitchAccount records the block for every account and switches only an auto row, to D8's pick excluding the launched account, with no fallback. D10 whole. The added entries 'Accounts are registered per hub' (the refusal at launch) and 'A worktree's account is machine-local' (rows stay in the hub's machine-local account directory, never in the hub's records).
Exports: shuttleengine.Worktree's resolved account value and its source; the row resolution step (resolve, check registration and login, pick for auto, write the row) and the row removal that account-at-worktree-create calls at worktree creation and teardown; dobbyengine.LookupAccount, whose chain project-chain-settings rebuilds; the false switch answer for a fixed row, on which usage-limit-wait holds the run.

The part changes these packages:

- internal/shuttleengine/claudeengine (about 1050 changed lines)
- internal/claudecli (about 80 changed lines)
- internal/shuttleengine (about 40 changed lines)
- internal/hubgeom (about 140 changed lines)
- internal/dobbyengine (about 200 changed lines)
- internal/beamsetting (about 20 changed lines)
