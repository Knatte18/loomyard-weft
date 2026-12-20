---
round: 2
ledger:
  - key: farm-cut-drops-three-only-checks
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
---

Round 1: one finding (F1, `decision`, MEDIUM): the `lymnet/farmserve` test cut removed the only checks found for the runner init reaping an orphan, the refusal with no go program on PATH, and a start refused while the server drains or has ended.
The choice between accepting the gaps and restoring the checks went to the run's parent.

Round 2: the arbiter ruled that all three checks be restored.
The round-1 fixer was not spawned, so none is in the tree at 080b94b7b and no hunk changed since round 1.
The review filed F1 as `scope`; relabelled `design`, since a ruled change is not implemented.
The fix is now fully stated by the review's text (three test restorations and corrected `Loosened-Check:` trailers in a new commit), hence `mechanical`.

Left unchecked by the round-1 review: the test rows, flows and rigs of `internal/driftengine`, `internal/orchengine`, `internal/orchcli` and `internal/beamcli`; the `orchcli`, `orch-cut`, drift and `beam-cut` Loosened-Check holders; D5's deletion list and D7's figures, since `_lym/landing/summary.md` did not yet exist.
The round-2 review was incremental and did not revisit these.
