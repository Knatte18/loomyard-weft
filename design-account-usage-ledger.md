# Claude account usage moves machine-wide, and every launch's status line records its account, kind, model and launch in a session ledger and sample log

`account-usage-ledger` · Task · feature, claude, cwd, shuttle, pattern · starting · Worktree-Create

Decision record: [Sketch](decision-account-usage-ledger.md)

Depends on: [`account-task-account`](design-account-task-account.md)

Filed from the Sketch `claude-accounts-design`.

Takes: account-registry's machine-wide directory and operator launch, and the machine's hub record in internal/hubregistry
Delivers: D6 whole: each account's usage record in the machine-wide store, written by the status line and the usage-limit switch with today's merge rule and lock; the once-only take of the newest per-hub reading; a block read as the latest of the machine store's and every hub's per-hub block. PATTERN-lym-files names machine-wide state under the user state dir. D7 whole: lym claude statusline <account> --kind --model --launch [--activity] on every launch lym builds, the operator launch included, with refreshInterval at the sample spacing; activity from the stamp or the transcripts; the ledger entry and the sample appended on a change or after a minute; 24-hour pruning; the named constants
Exports: the machine-wide usage record, the ledger entry {launch, account, hub, kind, model, last activity} and the sample {time, windows, active launches' kind and model} under the ledger's lock, which account-forecast reads

The part changes these packages:

- internal/shuttleengine/claudeengine (about 1050 changed lines)
- internal/lymdirs (about 20 changed lines)
- internal/shuttleengine (about 250 changed lines)
- internal/claudecli (about 80 changed lines)
- PATTERN.md (about 2 changed lines)
- pattern/PATTERN-lym-files.md (about 20 changed lines)
