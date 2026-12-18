---
verdict: CONTINUE
rationale: "F1 (MEDIUM) is relabelled from scope to design, so the round carries a gating finding: its own entry says the diff makes the asked remap only in CardPackages, leaves the root cause in the shared CardTargetDirs mapper, and breaks the batcher estimate for a card editing an existing extensionless file."
---

Departed finding: **F1**, effective class `design` (reviewed as `scope`), severity unchanged at MEDIUM.

The review entry itself shows the mislabel.
It says the answer key asks `internal/planparser` to count an extensionless file target for its parent directory, and that the diff does so in `CardPackages` alone.
It says the change description states that narrowing as a design decision which no ruling or added entry backs, and that the root cause remains in the shared mapper.
That is an implementation that does not make the change asked for and gives an incorrect result for the other callers, not one overlooked call site.
The proposed fix also changes the signature of `CardTargetDirs` and reaches its callers, so it is new text that a fresh reviewer should see.

F2 (LOW, `decision`) keeps its labels and does not gate on its own.

The round facts count 0 gating findings because they use the reviewed classes; the difference is the F1 relabel.
The review carries no `## Focus departures` section, and there is no earlier ledger.
No `PATTERN.md` entry is cited by either finding.
