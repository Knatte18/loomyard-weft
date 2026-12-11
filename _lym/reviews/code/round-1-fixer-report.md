---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed wording covered every teardown that may end the server, but StopServer (internal/reedengine/stopserver.go) runs kill-server with no server lock and no session check. The sentence is narrowed to teardowns that end the server only when no session is left."
---

## What changed

- F1, `internal/reedengine/overlay.go`:
  `reapSessionVia` is split into `killSessionForReap` (pane listing, descendant closure, `kill-session`)
  and `waitForReapedPanes` (the pane-children wait and its closing log line).
  `ReapSession` calls both back to back and now holds the timeout default.
  `endSessionByNameVia` releases the server lock after the socket-file wait and only then waits for the pane processes.
  The `EndSessionByName` doc says so.
  - The review left the socket-file wait's place unverified; it stays inside the lock.
    `removeStaleSocket` (`internal/reedengine/socketfile.go`) dials the socket and then removes the path,
    so a sibling boot outside the lock could bind a new server between those steps.
  - No test pins the release before the pane wait: the finding is not a coverage gap.
- F2, `_lym/landing/summary.md`: the Design decisions bullet states the span the code now holds.
  `lym loom validate-description` passes.
- F3, `internal/reedengine/overlay.go`: an absent session "kills nothing".
  The subtest `AbsentSessionTouchesNothing` is renamed `AbsentSessionGetsNoKill`, with its assertions unchanged.
- F4, `internal/reedengine/serverlock.go`: the `acquireServerLock` doc states the span for the teardowns that
  end the server only when no session is left, without listing the holders.

Commits: `3e8e55b4b` (F1, F3), `ddad6d693` (F4), `ec77d65ef` (F4), `8226976b1` (F3).

Checks:

- `lym gate test ./internal/reedengine` (tier 0) passed after the F1, F3 and F4 edits.
  The later edits are one doc comment and one subtest name.
- `lym gate test --tier 2 ./internal/reedengine -- -run 'TestEndSessionByName$' -v` passed on the final tree,
  with no skips.
- `lym loom lint-comments` passes.
- No test was added and no assertion changed, so nothing was red-checked.

## Self-check

- fix-code-correctness, LOW, the F4 sentence claims every teardown: fixed as proposed (narrowed).
- fix-code-consistency, MEDIUM, the same F4 sentence: fixed as proposed, merged with the above.
- fix-code-consistency, LOW, subtest name `AbsentSessionTouchesNothing`: fixed as proposed.
- fix-proposal, MEDIUM, the same F4 sentence: fixed as proposed, merged with the above.
- fix-proposal, LOW, the same subtest name: fixed as proposed, merged with the above.

## Disputed

None.

## Deferred

None.

## Rulings

None.
