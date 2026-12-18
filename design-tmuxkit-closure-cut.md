# Cut the import closure every test pulls in through tmuxkit

`tmuxkit-closure-cut` · Task · enhancement, testkit, gate · running · Code-Burler-Review

## Seen

`docs/research/finalize-webster-gate-time.md` sections 3 and 5:
273 of 274 tested packages import `internal/testkit/tmuxkit` from their tests,
and its production closure holds 12 more packages, among them `lymdirs`, `fsx`, `logger`, `lymcwd`, `lock` and `proc`.
A change to any of these, or to `go.mod` or `go.sum`, runs the whole tree under every diff scope;
110 of 698 landings since 2026-12-01 did so.
This costs most when the gate falls back to Neve, which it does whenever Septim is down.

## What to build

Cut the import closure every test package pulls in through `tmuxkit`:
a package whose tests use no tmux imports no tmux kit,
and what every test binary needs from its `TestMain` comes from a leaf kit that imports as few lym packages as it can.
After the change, a change to `internal/lymdirs` alone reaches only the packages that import it through code they use.

## Bounds

- No test is cut or replaced; the tests that start tmux still start a real tmux server.
- A package whose `TestMain` sets up shared state keeps it; only what it imports moves.
- The report names, in the change description, how many tested packages a change to each of the 13 closure packages reaches before and after.
