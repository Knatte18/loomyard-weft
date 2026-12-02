# A beam sets its orch's account and its tasks' account apart, both inherited

`task-account-not-inherited` · Note · bug, claude, config, batten

## Operator decisions (2026-12-02)

- A project or beam can put itself and every task under it on one account, such as P1 and all its tasks on account 2, or the prime (P0) and everything under it on account 1, and the setting is then inherited all the way down.
- It can also put its own orch session on one account and leave its tasks to `auto` or another account: the orch's account must not force the tasks'.

## Seen (2026-12-02)

On the scribe hub, `beam.account` set to 1 on the prime (P0) put every task under it on account 1: the board showed T1 `account 1 (inherited)`. The orch's account and its tasks' account cannot be set apart.

## Idea

Two settings, each inherited down the project and beam tree:

- `account`: the account of the beam's or prime's own orch session.
- `task_account`: the account of the tasks under it; unset, it follows `account`, so one setting still puts a project and all its tasks on one account.

A nearer project or beam overrides either setting for its subtree, and a task worktree's own row, set with `lym claude account set`, wins over both.