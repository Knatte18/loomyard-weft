# Measure a cold restore's sent bytes in each sandbox hub

`cold-restore-sent-bytes` · Task · research, shuttle · starting · Worktree-Create

Depends on: [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md)

## Why

Once each hub has one agent cache, a hub's first restore with a cold cache fetches every package.
Every request line and header counts against tenter's `session_bytes`.
If a hub's first cold restore sends more than that, tenter refuses it, and the restore fails until the operator raises the budget and approves the copy again on each machine.
On the record's figures that would hold for every TypeScript hub.

## Work

In each sandbox hub (`lyt`, `cs`, `sbone`), start a tented session with an empty agent cache and run the language's restore under a tenter policy with `mode: log`.
Record the sent bytes the log reports against `session_bytes`.
The orch writes the measuring policy into each sandbox hub's `_tenter/`, and the operator approves it with `lym tenter approve` from a host shell on the machine before the run.
Report a table of hub, language, sent bytes and the budget, and a proposed budget for each language whose restore passes the budget.
