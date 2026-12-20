No code change: the reported failure comes from the run environment, not the code.

**Left, not fixable from this worktree:** `lym gate test --gate darn-write` exits 1 because no farm is connected to the farm listener (peer `septim`).
`lym gate status` reports `farm.up: false`, "no farm is connected".

The check was re-run twice and failed the same way both times, now naming `tier0` where the report named `tier1`.

- `go vet` and the tier scoping ran.
- In the first re-run the farm run of `tier1` ended with no result, and the local fallback passed: 3859 discovered, 3854 passed, 0 failed, 5 skipped.
  The second re-run carried that pass.
- `tier5` ran no test, since its scope is empty.
- The gate output also says `tier0` is covered by `tier1` and not run separately, yet the call still fails for want of a peer for `tier0`.

**Way forward:** connect the farm (`lym gate farm start`, or `lym machine start` on a peer that serves as its own user), then run the gate again.
