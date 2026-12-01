# A task worktree takes its account row when batten or adopt makes it, and its teardown drops the row

`account-at-worktree-create` · Task · feature, batten, landing · draft

Decision record: [Sketch](decision-account-at-worktree-create.md)

Depends on: [`project-chain-settings`](design-project-chain-settings.md)

Filed from the Sketch `board-entry-claude-account`.

Takes: account-rows-at-launch's row resolution and removal steps; project-chain-settings' board-chain lookup, so an entry's own value reaches the row; battencli.PickWorktreeAccount (accountpick.go) and its callers battencli/wire.go and adoptcli/deps.go and foreground.go; the pair teardown's removal (pairteardown/teardown.go removeThrough).
Delivers: D5's creation side: where batten and adopt make a task worktree they resolve beam.account through D2's lookup and write the worktree's row, whatever the number of listed accounts, replacing battencli.PickWorktreeAccount (removed); an unregistered number, a missing directory or login, or a beam.account on an absent beam stops the run's Worktree-Create row with the ways forward instead of a Warn log; a rebuild of an existing pair keeps its row; a new worktree writes a fresh row from the entry's current value over a row its slug still holds; the pair's teardown drops its row. The added entry 'A worktree's account is machine-local and resolved anew on takeover': adopt on the machine that takes a worktree over resolves the entry's value afresh among that machine's registered numbers.
Exports: Nothing other parts read.

The part changes these packages:

- internal/battencli (about 220 changed lines)
- internal/adoptcli (about 80 changed lines)
- internal/pairteardown (about 100 changed lines)
