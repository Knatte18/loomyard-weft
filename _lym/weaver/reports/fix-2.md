# Verify fix 2

No code failure to fix; left unchanged, no commit made.

## Left: verify exited 1 with no failing test

The verify never ran a test.
It stopped while placing tier1, before any package ran:
the call's host is the farm, and the one listed peer, `septim`, has no farm connected to its listener.
`lym gate status` confirms it: `"farm":{"farms":[],"up":false}`, reason "no farm is connected".

This is the test host being unavailable, not a defect in the committed tree, so no source edit can clear it.
The way forward is operator-side: start the farm (`lym gate farm start`, or bring the farm machine up so it answers over SSH and dials the listener),
or connect another listed peer, then run the verify again.

The worktree is clean.
