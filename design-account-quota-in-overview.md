# Show the quota use of each Claude account where the operator looks

`account-quota-in-overview` · Note · feature, claude, batten

## Seen (2026-12-01)

lym records the usage windows of each Claude account from the status line of a session on that account, under `_bolt/.lym/claude/`.
`lym claude account show` prints them for each registered account, and only for the windows an account reported.
Since `98729944f` each session's status line also shows its own account's five-hour and seven-day use, leaving out a window with no reading.
On Neve, account 1 is on a plan with no five-hour limit while account 2 has one, and nothing shows that difference.

## Built (aecd18158, 2026-12-02)

The Bolt README's Settings table now has one row per account registered on the rendering machine,
with each window's use, reset and reading age, or that the account has not reported the window,
and a row naming the account a new `auto` worktree gets and why.
Status line readings are stamped with the time they were read.
Neither `lym batten overview` nor `lym beam status` shows the accounts yet.

## Idea (what is left)

Show every registered account in `lym batten overview` and `lym beam status`: per account, each usage window its plan has, the percentage used, when it resets, and when the reading was taken.
Name a window the plan of an account lacks as absent, rather than leaving it out, so a plan with no five-hour limit reads as such.
Mark a reading older than its window as stale.
