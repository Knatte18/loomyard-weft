# Fork git guard reads quoted-heredoc data as a git command and fails the review round

`fork-git-guard-heredoc-data` · Note · bug, process, burler

Imported from [issue #484](https://github.com/Knatte18/loomyard/issues/484).

## What happened

A run halted `failed` at Code-Burler-Review (anomaly `producer-hard-failure`).
The review fork's command was a test loop: it matched a pattern with `grep` against a list of example command strings fed through a quoted heredoc (`done <<'LIST'`).
One of the example strings was a `git mv` line.
No git command was executed by the script.

lym's report (the fork's command elided, home paths removed):

> shedadapters: Code-Burler-Review (burler-review): round 1 attempt 1: review: burler: fork "<transcript>" ran a git-mutating command ("..."), counted as a state-changing git command outside every repository the fork created, run in the command's starting directory — a fork must never run a state-mutating git command that may change a repository it did not create; way forward: inspect the target's working tree, HEAD, branches, tags and remotes for what the fork changed, undo it, and resume the run

Heredoc lines that are plain data in that command include `git mv app/s /r/_lym/s` and `git -C /r mv app/s _lym/s`.

## Why it is abnormal

The fork-command check reads the body of a quoted heredoc as commands.
A harmless command fails the whole round, and the way forward asks for an inspection and undo of changes that never happened.

## What to do

Have the check treat a heredoc body as data unless the heredoc feeds a shell, and add this case to its tests.

Provenance: lym-dir-outside-anchor/loom-halt.md
