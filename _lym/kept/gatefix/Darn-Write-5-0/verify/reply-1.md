Fixed `internal/gatecli.TestFarmPair`:
its fake SSH package answers listed only `git` and `tmux`, while the hub's runs also need `gcc` and `jq`.
Both answers now report them installed.
The assertions and the product code are unchanged.

The fix is committed.
`lym gate test --gate darn-write` exits 0 with no failures.
Some of its tests were skipped, one of them because `node` is not on this machine's PATH.

Nothing from the report is left unfixed.
