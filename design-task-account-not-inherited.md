# A task picks its own account instead of inheriting its beam's

`task-account-not-inherited` · Note · bug, claude, config, batten

## Operator decision (2026-12-02)

A task spawned by a beam, or by the prime, is not bound to its beam's account. `auto`, or an account set on the task itself, decides the task's account, whatever account the beam's own session runs on.

## Seen (2026-12-02)

On the scribe hub, `beam.account` set to 1 on the prime (P0) put every task under it on account 1: the board showed T1 `account 1 (inherited)`. Moving the orch to one account then moved every task with it.

## Idea

Split the setting: one key for the account of the beam's or prime's own orch session, and one for its tasks, which defaults to `auto`. A task worktree's own row, set with `lym claude account set`, still wins.