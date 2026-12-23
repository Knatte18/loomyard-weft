---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
    answer: "Settled by the added entry titled \"Added after Discussion (parent, 2026-12-23): The farm keeps its check of the hub until D7 replaces it (plan review round 1, F2)\"; card 5 keeps the check and card 6 moves AdmitPeerBlocked to the next free value."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: "Settled by the added entry titled \"Added after Discussion (parent, 2026-12-23): Proved keys of unrecorded callers stay outside the cap, and the plan says so (plan review round 1, F8)\"; card 7 states that nothing bounds the files behind the WSL port proxy."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: The fixer's wording, that no farm coverage drops, is correct.
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
---

Every prior finding is resolved, and the changed hunks carry no blocking defect.

## Rejected

- `internal/peercli#deps.keptOffStays` is missing from cards 8 and 10, which is below the bar for a new finding in an incremental round.
  It builds a `farmcore.PeerEntry` for the kept-off lines of `lym peer list` (`internal/peercli/list.go:131`), as `resolvePeer` does for runs.
  Card 5 lists it, but card 8 adds `Farms` and `BlockedBy`, and card 10 adds `SSHOnly`, without it.
  Built to its targets alone, card 8 leaves every entry there farming for no one,
  so the kept-off row of `TestPeerVerbs` prints the unwanted `hub gamma:` line (`internal/peercli/cli_test.go:1044`),
  and the implementer may fix a failure its card causes outside the targets.
  No planned test covers the card 10 half: an SSH-only peer would count as taking runs, and its hub would lack a `keep_off_does_not_move` line.
  Listing the member under Edit in both cards, to fill the new fields, would close it; that target change was not overlaid.
- On an own-user WSL machine without systemd, card 11's `systemctl --user restart` restarts nothing,
  since the peer service runs there as a detached process (`lymnet/farmserve/unitstarts.go:111`).
  It is below the same bar.
