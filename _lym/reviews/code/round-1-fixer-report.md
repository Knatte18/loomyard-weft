---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: The proposed "in interactive mode, where the operator approves" is wrong for auto mode, which also posts the notice, because `raddleProposeVerb` posts it whenever the mode is not parent (`internal/loomcli/raddleverbs.go:135`). The three sites now say "outside parent mode".
---

## Changes

- F1: `internal/loomcli/raddleverbs.go` (`raddle-propose` and `raddle-approve` long help) and `docs/overview.md` (raddle verbs paragraph) now say the waiting notice goes out "outside parent mode" instead of "when the operator approves".
  The commit `loomcli: fix F1 — say the waiting notice goes out in interactive mode, not at approval` first applied the proposed wording as written.
  The self-check's fix-proposal lens showed that wording wrong for auto mode, so a second commit, `loomcli: fix F1 — say the waiting notice goes out outside parent mode, as the code posts it`, replaced it.
- Fixed differently: the proposed wording "in interactive mode, where the operator approves" was not kept, for the reason above.
- No test added or changed: the edits touch help strings and one doc line only, so no red-check applies.
- Checks: `lym gate test --guards ./internal/loomcli` passed on the final tree, and `lym loom lint-comments` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: LOW, the "interactive mode" wording narrows the notice to one mode while auto mode also posts it: fixed differently, as F1 above.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
