# Fork git guard reads quoted-heredoc data as a git command and fails the review round

`fork-git-guard-heredoc-data` · Task · bug, process, burler · draft

Depends on: [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md)

Imported from [issue #484](https://github.com/Knatte18/loomyard/issues/484).

## What happened

A run halted `failed` at Code-Burler-Review (anomaly `producer-hard-failure`).
The review fork's command was a test loop that matched a pattern with `grep` against example command strings fed through a quoted heredoc (`done <<'LIST'`).
One of the example strings was a `git mv` line, such as `git mv app/s /r/_lym/s`; the script executed no git command.
`shuttleengine` reported the fork as having run a git-mutating command, and its way forward asked for an inspection and undo of changes that never happened.

## What to do

Have the fork-command check treat a heredoc body as data unless the heredoc feeds a shell, and add this case to its tests.
