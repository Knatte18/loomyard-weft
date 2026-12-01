# Show the quota use of each Claude account where the operator looks

`account-quota-in-overview` · Note · feature, claude, batten

Depends on: [`account-at-worktree-create`](design-account-at-worktree-create.md), [`account-board-column-docs`](design-account-board-column-docs.md)

## Seen (2026-12-01)

lym records the usage windows of each Claude account from the status line of a session on that account, under `_bolt/.lym/claude/`.
Only `lym claude account show` prints them, and only for the windows an account reported.
On Neve, account 1 is on a plan with no five-hour limit while account 2 has one, and nothing shows that difference.

## Idea

Show every numbered account, and `default`, in `lym batten overview` and `lym beam status`: per account, each usage window its plan has, the percentage used, when it resets, and when the reading was taken.
Name a window the plan of an account lacks as absent, rather than leaving it out, so a plan with no five-hour limit reads as such.
Mark a reading older than its window as stale.
