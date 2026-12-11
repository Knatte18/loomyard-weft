---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/serverlock.go:57
    summary: "Down's own kill of the last session makes tmux exit, and a listing that races the exit fails with `server exited unexpectedly` or `lost server`, which IsNoServer misses, so Down skips the discover stop, socket removal and server wait and reports EndedServer=false; on Windows no listing error is ever recognised as no server."
    fix: "In endSessionAndEmptyServerLocked (internal/reedengine/serverlock.go), when the listing errors and IsNoServer(err) is false, decide by the OS process table instead of the error text: take the teardown branch when e.serverProcessesOnSocket() returns no pid (it exists in proctree_linux.go:110 and proctree_windows.go:78), and leave the server up with the Warn only when a process still holds the socket. To keep the ListingFails row meaningful, add an Engine test seam beside ensureServerGone in lock.go (for example `serverProcesses func() []int`, nil selecting e.serverProcessesOnSocket) and have the ListingFails row script one live pid; add a row whose listing fails with `exit status 1: server exited unexpectedly` and no pid on the socket, expecting wantEnded and wantMarker. Unverified: that the ListingFails row still fails once the leave-up branch is broken, after the seam is added. Update the comment at serverlock.go:54-55, the endSessionAndEmptyServerLocked doc, DownResult.EndedServer (lifecycle.go:63-64) and doc.go:46-47 to say a listing failure ends the server only when no process holds the socket."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/reedengine/serverlock_test.go:358
    summary: The new test pins the server lock only on the boot's session checks, never on the spawn itself, so a change that released the lock before spawnSession would bring back the sibling-kill race with every test green.
    fix: "In TestEnsureServerAndSession_HoldsTheServerLockWhileItChecksForItsSession (internal/reedengine/serverlock_test.go), set e.toldTmux = true (field at lock.go:37; with it spawnSession sends new-session through e.tmux, lifecycle.go:488-495) and record(\"new-session\", errors.New(\"spawn refused\")) so the spawn runs through the fake and returns an error. Assert that new-session is among the calls made under the lock. Rename the test and its doc to say the lock is held from the session check through the spawn. Unverified: that no other fake answer is needed between the capability probe and new-session on the toldTmux path."
---

The diff adds a hub-wide flock, `reed-server.lock` in `Geometry.LogsDir`.
`Down` holds it across kill-session, the listing and the server teardown.
`ensureServerAndSessionLocked` holds it from after the capability probe to its return.
That closes the race the board entry names, and the stale doc comment on `Down` is corrected.
No finding blocks.
The two MEDIUM findings are about the new listing rule's handling of a server that is exiting, and about a gap in the lock test.

### [MEDIUM] Down's listing rule misreads the server that exits after Down kills the last session
**Location:** `internal/reedengine/serverlock.go:57`
**Issue:** Reed never sets `exit-empty`, so tmux exits by itself once Down kills the last session.
`probe.go:118-119` records that a client connecting while a server exits fails with `server exited unexpectedly`.
`IsNoServer` (`overlay.go:204-213`) matches only `no server running on` and a missing socket.
On that race Down now returns `(false, nil)`: it writes no discover stop, runs no `ensureServerGone`, removes no socket file, and reports `EndedServer=false`.
`reedcli/up.go:143` then skips its wait for the watchdog to leave its loop.
The `ListingFails` row pins `lost server`, which is tmux's message for a server that went away, as a failure that must leave the server up.
On Windows, `proctree_windows.go:1-3` and `reedcli/watchdog.go:188-193` record that CLI probes exit the same with or without a server, so no listing error there is ever taken as no server.
`doc.go:270-271` already states the package's rule: no CLI exit code is trusted as a death signal.
The new branch trusts one.
The lens code-correctness and code-affected-set reports both raised this; it is kept once here.

### [MEDIUM] The boot's lock test stops short of the spawn
**Location:** `internal/reedengine/serverlock_test.go:358`
**Issue:** The race is between Down's empty-listing check and a sibling's spawn, so the lock must cover the spawn.
The test's fake tmux is never reached by the spawn: the missing tmux binary fails `CheckTmuxFloor` first.
Its assertions cover only `has-session` and `list-sessions`.
The commit message says the lock covers "a session boot's span from its session check through its spawn".
No test would catch a lock released before `spawnSession`.
The behavior guards sibling sessions against being killed mid-run, which the rubric counts as critical, so this is MEDIUM.

## Rejected

- code-scope finding 1 (LOW scope, no-server carve-out from "treat a listing error as do nothing"): a no-server error is not a listing of a live server. The branch kills nothing alive and keeps the discover stop on Down's normal last-session path. The goal's point, that a transient error must not kill live siblings, holds.
- code-correctness F2 (Windows no-server never recognised): the same defect as F1, which now covers Windows through its process-table fix.
- code-affected-set finding 2 (LOW consistency, `doc.go:270` and `watchdog.go:188-193` contradict the new rule): this is evidence of F1, not a separate defect. Fixing F1 makes the code agree with both docs again.

Focus entries, each settled:

- Server-ending paths. The stale-holder reap, the zombie reap and `endServerWithoutReedSessionLocked` all run inside the boot and now hold its server lock.
  `StopServer` is the hub-wide stop and is meant to end everything.
  `EndSessionByName` (`overlay.go:307-330`) stays unlocked and still ends the server on any listing error.
  The board entry names only Down's check and kill and a session boot, so the answer key requires none of the rest. The summary records them as a follow-up.
- Lock span. Every path that creates a session reaches `new-session` only through `ensureServerAndSessionLocked`, which holds the lock through to the session existing.
  `BootArea` is an RPC to the supervisor and takes no reed lock.
  The revival return releases the lock before `reviveEarlierWorktrees` runs.
  Nothing inside the span takes the server lock or an op lock again.
- Values read before the lock. `serverPID` and `panePIDs` are read before Down waits for the lock.
  A stale `serverPID` is spent only on an empty listing, and then only as a bounded wait before the socket scan.
  `panePIDs` belong to this session alone.
  When `acquireServerLock` fails, Down returns before kill-session, leaving the session, its state and its launch scripts in place with the error reported.
- Listing failures. These are covered by F1.
  Apart from that, the docs and callers match the code.
- Lock identity. Each geometry builder (hubgeom, standalonegeom, tmuxrec, the test fixture) gives `LogsDir` the same scope as its socket key.
  The log prune and `logger.SweepDir` match only their own file-name patterns, so neither removes the lock.
- Tests. Every assertion of the removed `TestDown_WritesTheDiscoverStopWhenTheSessionListingFails` survives in the `NoServerAnswersTheListing` row, the touch-after-stop check included.
  `serverlock_test.go` does not reach the spawn: see F2.
