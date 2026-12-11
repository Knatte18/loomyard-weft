---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed wording, that the filing write releases the filed tasks, is false for a beam-shape filing and for a parked part: internal/loomshed/raddlefile.go:443 sets ReleaseParts only for a non-beam shape, and internal/boardengine/raddlefile.go:155-156 releases only unparkedParts. The comment now names that condition and keeps the proposal's conclusion that a run may already have started."
---

## Changes

- F1, fixed differently: `internal/loomcli/raddlewiring.go:249-250`, the comment above the steps-warning loop in `raddleFileDeps`' `File` seam, now reads
  "A filing other than a beam's releases its unparked tasks in the filing write, so a filed task's run may already have started when the parent reads this warning."
  The line after it is unchanged, and so is the code.
  The first commit `c120e6999` applied the proposed wording.
  The self-check showed that wording was too broad, and `cd9458eae` narrows it.
  Comment-only change, so no test was added or red-checked.
  `go build ./internal/loomcli`, `go vet ./internal/loomcli` and `lym loom lint-comments` pass.
- F2 is `decision`-class and is held by the parent, so this report leaves it out.

## Self-check

- fix-code-correctness, MEDIUM: the comment said the filing write always releases the filed tasks. Fixed (`cd9458eae`).
- fix-code-consistency, MEDIUM: same finding, merged with the one above. Fixed (`cd9458eae`). Its twin search found no other comment to change.
- fix-proposal, MEDIUM: same finding, merged with the one above. Fixed (`cd9458eae`).

## Disputed

None.

## Deferred

None.

## Rulings

None.
