No code change and no commit: the reported failure comes from the run environment, not the code.
The worktree is clean.

**Left, not fixable from this worktree:** `lym gate test --gate darn-write` exits 1 because no farm is connected to the farm listener (peer `septim`), so no listed peer can take `tier0`.

- I re-ran the gate once, and it failed the same way.
- `lym gate status`, checked after that run, still reports `farm.up: false`, "no farm is connected".
- That run carried an earlier `tier1` pass of this tree, so it ran no `tier1` test.
  `tier5` ran no command, since its scope is empty.
- The output says `tier0` is covered by `tier1` and not run separately, yet the call still fails for want of a peer for `tier0`.
  That looks like a fault in the gate tooling; I did not investigate it.

**Way forward:** connect the farm (`lym gate farm start`, or `lym machine start` on a peer that serves as its own user), then run the gate again.
A gate run before the farm connects will probably fail the same way.
