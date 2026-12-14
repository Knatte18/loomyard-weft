---
verdict: CONTINUE
rationale: "Round 1 carries 2 BLOCKING findings (F1, F2) and 3 design findings at MEDIUM (F3, F7, F10), so the loop has not converged; no finding is relabelled."
---

The round is gating on five findings.

- F1 (BLOCKING, decision): card 6 treats a handshake-version mismatch as a failed release. The review puts the choice to the parent.
- F2 (BLOCKING, consistency): card 4 breaks a tier1 update test that no card lists.
- F3 (MEDIUM, design): `updater.swap` has one wrong exit and two unstated ones.
- F7 (MEDIUM, design): card 2's BuildDown exemption cannot be decided at report time.
- F10 (MEDIUM, design): the first-pin write, the repin and the install lock path are left open.

F1, F9 and F17 are class `decision` and each asks the parent to choose.

No class or severity is departed from the review's own labels.
The review carries no `## Focus departures` section.
No finding cites a PATTERN entry, so none takes the declared-change weight.
