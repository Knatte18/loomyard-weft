Blocked: nothing fixed, no code changed, no commit.

**Left:** the `gate test` failure on tier1.
The farm is not connected, so tier1 found no peer to run on and ran no test.
The report names no code failure, and no result here says whether the change passes its tests.

- `lym gate test --gate darn-write`, re-run, failed with the same error.
- `lym gate farm start` failed: `the farm machine does not answer over SSH at ssh://lymfarm@100.106.191.82:2222: kex_exchange_identification: read: Connection reset by peer`.

**Way forward** (on the farm machine, for the operator or `ly:orch`):
check that it is on, approves this machine as a peer and has run `lym peer start`.
Then run the gate again.
