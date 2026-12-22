Blocked: nothing fixed. The listed failure is the test farm being unreachable, not a code fault, and no source change clears it.

## The failure left

The `darn-guards` pass ran no tests: `the call's host is farm, and no listed peer can take tier0: the peer septim: no farm is connected to the farm listener`.

- `lym gate test --gate darn-guards`, run twice, failed the same way.
- `lym gate test --gate darn-write` failed the same way for `tier1`.
- `lym gate farm start` failed: `the farm machine does not answer over SSH at ssh://lymfarm@100.106.191.82:2222: ssh: connect to host 100.106.191.82 port 2222: Connection timed out`.

## What the operator or parent has to do

Check that the farm machine is on, approves this machine as a peer and has run `lym peer start`.
Then re-run `lym gate farm start` and the gate.

No guard or test has judged this tree.
No file in the repository was changed or committed, and the worktree is clean.
