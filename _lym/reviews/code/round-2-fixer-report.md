---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The board entry asks internal/battencli's git calls per tier1 run to fall by half: from 8,476 to 4,238 or less. The tree measures 5,464, so 1,226 more must go. The folds the finding lists merge tests that each copy a hub, and a copy costs about seven git processes (docs/research/test-git-call-sources.md line 102; commitRelocatedBinding in internal/hubforge/template.go runs one commit and one push), so they save under a tenth of the gap and were not made. The parent's decision forbids filtered measurement calls, so the cost of the pair builds and of the code under test per flow is unmeasured; reading the tests found no way to 4,238 that keeps every asserted behaviour, which is unproven either way. The parent must record one of: accept 5,464 and drop the halving bar; or keep the bar, name which asserted behaviours may be dropped or allow per-flow measurement calls, and send the run back to a step that redesigns the flow tests."
---

## Changes

- F1 (deferred): no code or test changed, so there was no gate to run, nothing to red-check and nothing to commit.
  The change description's To check section now states the bar and why merging the remaining hub copies does not reach it.
  `lym loom validate-description` passed.
  The git-call figures in the study and its index entry are unchanged.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: LOW, the added bullet held two sentences on one over-long line: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

- F1: the halving bar is unmet at 5,464 git calls against 4,238.
  The reason and the decision that closes it are in the entry above.

## Handed to the parent

## Rulings
