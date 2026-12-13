# Dobby retries a start that failed on a held board lock instead of mailing the orch

`dobby-start-board-lock-retry` · Task · bug, dobby, board · starting · Worktree-Create

Depends on: [`triage-release-at-full`](design-triage-release-at-full.md)

## Seen

On 2026-12-13 the dobby failed to start three freshly released tasks (broker-test-tenter-store, fixer-commit-staged-sweep, triage-quiet-period) with:

> batten run: the catch-up failed: board: a held board lock deferred the push of the commit, and the board is still ahead of origin: run `lym board sync`, then re-run the verb

Each came to the orch as a notice, and each start went through once the orch ran `lym board sync` and `lym batten run <slug>`.
The lock was held by the orch's own release writes a moment before, so the failure is transient and the way forward is mechanical.

## Idea

When a start fails on this cause, the dobby runs the board sync itself and retries the start on its next tick,
and mails the orch only when the retry fails again.
