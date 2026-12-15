# Route a tented session's records and board git writes through the broker

`tent-records-git-via-broker` · Task · feature · starting · Worktree-Create

Depends on: [`tenting-na-without-landlock`](design-tenting-na-without-landlock.md)

## The gap

The shipped agent policy, `internal/tenting/agentpolicy/grants.yaml`, no longer grants a tented session any write on the code store's `objects`, `refs` or `logs`:
the session's code-store git goes through lym's git shim and the strand broker, and the host runs it on the session's own branch.

The records store keeps its write grants.
The policy still grants `[read, write]` on Bolt's common dir's `objects`, `refs` and `logs`
(the `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs` grants, under the `bolt_git_common_dir` placeholder).
So a tented session can still move, delete or forge any branch of the records store, Bolt's own included,
and make an existing object id read as content it chose, which git outside every tent then reads.

## Why it is a design of its own

lym's own verbs write the records store from inside a tent every day: `lym board`, `lym loom decision add` and the records commits of a run.
Closing these grants therefore means routing those verbs' records and board git writes through the broker to the host,
as the code store's writes now go, rather than a change to the policy alone.

## Change

Route a tented session's records and board git writes through the broker, run on the host,
then drop the `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs` grants from the shipped agent policy and tenter's matching test data,
and add those three directories to the paths the tent check probes for writing.
