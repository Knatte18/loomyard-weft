---
verdict: CONTINUE
rationale: "Round 1 carries three design findings at MEDIUM (F1, F2, F4), which the decision rule gates on; no finding is BLOCKING."
---

The latest round holds 12 findings: 0 BLOCKING, 4 MEDIUM, 5 LOW and 3 NIT.

The three gating findings are:

- F1: an SSH link records the destination host `invalid IP` (`lymnet/peerservice/link.go:279`).
- F2: the block verdict can be lost on an SSH link (`lymnet/peerservice/sshlink.go:198`).
- F4: a refused-login message names a flag that does not exist (`internal/gatecli/farmssh.go:377`).

F3 is MEDIUM but of class `scope`, so it does not gate.

No finding is relabelled. The review has no `## Focus departures` section, so there is none to ratify or reject. No finding cites one of the declared PATTERN changes.
