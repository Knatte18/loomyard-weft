# docs: trace the session_bytes overruns to tented .NET restores

Tented sessions overran the proxy budget `session_bytes: 16384`.
This change records why in `docs/tenter-network.md`:
tented .NET restores open many tunnels to `api.nuget.org` at once, and together they can send more than the budget allows.
The page also records what a tented Claude Code session sends, so a budget can be set from measured figures.
The trial report that notes the reported overruns, and its index entry, now point to that basis.

This is documentation only, and it does not stop the overruns.
The shipped policy in `internal/tenting/agentpolicy/grants.yaml` keeps `session_bytes: 16384`,
while the example policy block in `docs/tenter-network.md` shows 1048576.
The shipped value is left as it is here: raising it belongs with the move to a tenter release
whose policy fixture carries the larger figure.

To check by hand:

- The figures in the restore bullet under "What the block bounds" in `docs/tenter-network.md`,
  against tenter's proxy events, which the repository does not hold.
- That a restore which must download a package fails under the 16384 budget is an expectation, not a measurement.

## Merge danger

**Door:** two-way
**Blast radius:** docs
