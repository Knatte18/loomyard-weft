---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The proposal named only the driver session and the strand broker as the waiter's process. A Go driver runs the waiter in its own process (driverStep in internal/loomcli/drivewiring.go and internal/battencli/drive.go), so the comments name that case too."
  - id: F3
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

- **F2** (fixed differently): the comments in `internal/dobbyengine/passes.go`, `internal/dobbyengine/doc.go`, `internal/battencli/dobbyreads.go`, `internal/shedverbs/doc.go`, `internal/shedrun/paths.go`, `internal/battenshed/innerrun_haltquiet.go` and `internal/battenshed/doc.go` now claim only what the beat shows: a process ran the `--until-stop` waiter within the stale window.
  They name that process for an llm driver, a tented one and a Go driver.
  The `strandSeenSinceNone` comment now says a waiter ran, not that a driver strand came up.
- **F2**, change description: `_lym/landing/summary.md` carried the same two claims and is reworded; `lym loom validate-description` passes. It is not committed here.
- **F3**: `DriverBeatLive` reads a beat `DriverBeatStale` or more ahead of now as not live.
  No test added: the case is not one that broke before or guards something critical.

Commits: `d739d90f8` (F2, F3) and `0da6a7b2a` (self-check follow-up on F2).
`lym gate test --guards` over the changed packages passed before each commit, and `lym loom lint-comments` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the change description still made F2's claims: fixed.
- fix-code-consistency, LOW, bare `DriverBeatStale` in packages that do not declare it: fixed.
- fix-proposal, MEDIUM, the driver-process claim was false for a Go driver: fixed.
- fix-proposal, LOW, bare `DriverBeatStale`, the same as the consistency finding: fixed.

The fix-proposal fork also remarked, outside its lens and not as a finding, that `strandSeenSinceNone` reads a future-dated beat as newer than a rewritten `none` marker.
This round did not change that behaviour.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
