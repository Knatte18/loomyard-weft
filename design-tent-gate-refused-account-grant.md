# Tented agent gate call refused over its writable account grant

`tent-gate-refused-account-grant` · Note · bug, gate, shuttle

Depends on: [`area-trial-lyt`](design-area-trial-lyt.md)

## Seen

In the lyt sandbox trial `area-trial-lyt` (report `docs/research/area-trial-lyt.md`, step 3),
a tented agent ran `lym gate test --gate darn-write ./services/api` once, and the gate refused before any test started.
The refusal said the start is nested in another tenter start,
and that the `account` grant covers a token file of the trusted route `anthropic`, `.credentials.json`, with write,
so lym runs no code of the worktree under it.
No local gate tier has yet been seen running tests under the tent policy.

## Idea

A gate tier a tented agent starts runs the worktree's code under a policy without the agent's `account` write grant,
so tenter's guard against worktree code beside a writable token file holds and the tier still runs.
The run finds whether the fix lies in how lym nests the gate's tenter start or in the grants the agent fixture gives.
