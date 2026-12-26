---
verdict: CONTINUE
rationale: "Round 1 carries two gating findings, both design at MEDIUM: F1 (a count picked during a listed program is dropped on a feed restart or report gap, lymnet/peerengine/gaming.go:164) and F2 (an undecodable host-cpus.json blocks every report, gaming change and share view, lymnet/peerengine/cpushare.go:208)."
---

Round 1 has 12 findings: no BLOCKING, 2 MEDIUM, 9 LOW and 1 NIT.
F1 and F2 are of class `design` at MEDIUM, so the decision rule gives `CONTINUE`.

No finding was relabelled.
No finding cites a broken `PATTERN.md` or `PATTERN.local.md` entry, and the review states that none is broken.
The review has no `## Focus departures` section, so there is nothing to ratify or reject.
This is the first round, so no key recurs.
