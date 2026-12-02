# beam.task_account sets the tasks' account apart from the orch's, and the board shows the account a running task uses

`account-task-account` · Task · feature, dobby, cwd, board, claude, batten, config, pattern · starting · Worktree-Create

Decision record: [Sketch](decision-account-task-account.md)

Depends on: [`account-letters`](design-account-letters.md)

Filed from the Sketch `claude-accounts-design`.

Takes: account-letters' letter values, resolution and row pick record
Delivers: D11 whole: beam.task_account in the per-task keys and the beam template, set only in the prime's or a beam's beam.yaml, refused on a plain project's entry; dobbyengine's one lookup gives a task its pinned row, else its entry's account, else the nearest place's task_account, else its account, and an orch its own account; the board's Settings table shows task_account and its place. It also builds D9's pin clauses and D13's task-worktree clause: the row's pin marker, written only by lym claude account set <letter> in a task worktree and cleared by set auto; a row without it is read only for display. PATTERN-config-layers' per-task section lists task_account. D14 whole: the README's account column, board.html, which gains the column, and lym board list --text show the resolved setting and, for a task with a row on the rendering machine, the latest session's letter, such as auto → B
Exports: the lookup's task account and orch account, which account-orch writes through and account-pick-admission resolves

The part changes these packages:

- internal/dobbyengine (about 220 changed lines)
- internal/hubgeom (about 80 changed lines)
- internal/boardengine (about 300 changed lines)
- internal/boardcli (about 180 changed lines)
- internal/shuttleengine/claudeengine (about 150 changed lines)
- internal/claudecli (about 60 changed lines)
- internal/battencli (about 40 changed lines)
- pattern/PATTERN-config-layers.md (about 30 changed lines)
