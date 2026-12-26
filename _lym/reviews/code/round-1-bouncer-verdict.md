---
verdict: CONTINUE
rationale: "Round 1 carries two gating design findings at MEDIUM: F1 (a kept-off language runs locally after a failed restore, internal/gatecli/farmchoice.go:150) and F2 (a restore that writes its assets file outside obj refuses pinned and finalize gates for good, lymnet/farmcaller/nugetrestore.go:71)."
---

The loop has not converged.
The latest review has nine findings: no BLOCKING, two MEDIUM, six LOW and one NIT.
Both MEDIUM findings, F1 and F2, are class `design`, so the decision rule gives `CONTINUE`.

No finding was relabelled.
No finding cites a `PATTERN.md` or `PATTERN.local.md` entry.
The review has no `## Focus departures` section, so there is no departure to ratify or reject.
This is the first round, so there is no earlier ledger.
