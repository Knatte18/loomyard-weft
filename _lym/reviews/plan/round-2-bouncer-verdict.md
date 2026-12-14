---
verdict: CONTINUE
rationale: "Round 2 carries two BLOCKING findings: F12 (the re-exec'd view server never calls proc.ReapInheritedChildren) and F13 (the tier1 serve test depends on real time and can hang)."
---

The decision rule gives `CONTINUE` while the latest round carries any BLOCKING finding, and round 2 carries two.

- F12 (class `scope`, BLOCKING) cites PATTERN-child-processes and decision D1.
- F13 (class `design`, BLOCKING) cites PATTERN-test-speed.

No finding was relabelled. The review has no `## Focus departures` section, so there is none to ratify or reject.
The review raises F12 and F13 off the changed hunks, on the ground that each breaks a listed constraint. Both stand as BLOCKING.

All eleven round 1 findings are reported resolved, so none of the keys open in an earlier round is still open.
