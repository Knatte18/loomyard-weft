# Test what the gate farm listener accepts from a tented session

`farm-listener-tent-test` · Task · feature, farm, gate

Depends on: [`strand-identity-tent-check`](design-strand-identity-tent-check.md)

## Seen

tenter's lym-agent policy grants a tented session connect on Bolt's farm listener, by design (ten:orch, 2026-12-11).
What the listener then accepts is lym's to test, not tenter's.

## Idea

A test connects from a tented session to the farm listener and checks that it accepts only a gate tier request for the caller's own worktree.
A request naming another worktree, a raw command or a config change is refused.