---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1: `readPeer` reads SO_PEERPIDFD beside SO_PEERCRED, and `serveClient` reads the peer before the first message and closes the pidfd when it returns.
  A reaped peer is tented with no pid.
  `peerRefusal` refuses an exited peer before the tent check and again after the placement.
  The first check runs before the untented return, so a reused pid that reads as untented is refused too.
  `farmlisten/doc.go` and `PATTERN-gate-farm.md` describe it.
- F2: `runFarmListen` refuses a start in a tent or a narrowed session, and `farmdoc.go` lists the refusal.
- F3: `peerRefusal` runs the placement in its own goroutine and returns a refusal when the connection's context ends first.
- F4: both bullets of "Tented gate calls" say what holds them.
  The first one also names the exited-process refusal as held by review alone.
- F5: the placement-error refusal names a way forward, and the `PeerWorktree` doc no longer promises one in the error.
- F6: an empty placed worktree is refused as "cannot be placed".

No test was added or changed, since no finding is a coverage gap, so there was nothing to red-check.
The exited-process, context-cancel, empty-worktree and listener-start refusals have no test.

Commits: `85da0e791` (F1, F3, F4, F5, F6), `8f44dfbed` (F2), `7c917b87d` and `c628e9a98` (self-check).

The last gate run, `lym gate test --upto 2` over `internal/testkit/tmuxkit`, `internal/gatecli` and `internal/farmlisten`, passed with no failure.

## Self-check

- fix-code-correctness: no findings. Its note outside its lens is the consistency finding below.
- fix-code-consistency, LOW: the docs stated the exited-process refusal for every kernel.
  Fixed: `farmlisten/doc.go` and `PATTERN-gate-farm.md` limit it to a kernel that hands out a pidfd.
- fix-proposal, LOW: the F2 guard makes the direct `listen` tests fail when they inherit `LYM_AREA_NARROWED`.
  Fixed: the test kit `tmuxkit` clears it beside the tent mark.
  The failing case was read from the code, not run.

## Disputed

## Deferred

## Rulings
