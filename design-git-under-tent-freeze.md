# Run lym's host git in a worktree only while tenter has frozen the tented start

`git-under-tent-freeze` · Note · enhancement, git, shuttle

Depends on: [`pane-scope-delegate`](design-pane-scope-delegate.md)

## Aim

Between tenter's clean git check of a worktree and lym's own git run there, a tented agent can still plant a hook or a program-running config key, which lym's host git would then run outside the tent.
The operator accepted tenter's freeze design on 2026-12-11: lym runs every host git child in a worktree with a tented start, the pusher and the gate's fingerprint included, only while tenter has frozen that start's cgroup after a clean git check, and thaws it after.

## Conditions (operator decision 2026-12-11)

- The freeze has a hard timeout; on timeout tenter thaws and lym's git does not run.
- tenter refuses rather than freezes while a process of the start holds a git lock (index.lock or a ref lock) in the worktree.

## Waits on

tenter's freeze verb (tenter's git-watch-closures work) landing in the tenter version lym pins; plan this note into a task once it has.