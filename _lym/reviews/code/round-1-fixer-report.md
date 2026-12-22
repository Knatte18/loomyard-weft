---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

- F1 (`e1961c8c0`): `decisionRuleVerb` judges the Describe row before it reads the scope, and refuses an open scope only when the row notifies.
  The verb's doc comment, the `rule` help text and `doc.go` say so.
  `TestDecisionRuleVerb` got the rows `DescribeRefusesOnAnOpenScope` and `DescribeRecordsANoChangeCallOnAnOpenScope`.
  Red check: both rows ran at tier 0 before the code change and failed with the open-scope refusal.
- F2 (`a88721c50`): `decisionWayScopeClosed` and `parentReviewWayDecision` state the Describe limit.
- Self-check fixes (`e75850575`):
  - The `ruling.go` header, the `rule` short and long help, and the `decision` group help no longer say a ruling is recorded only once the scope closed.
  - The landing's Rulings section opens with "The rulings made on the run:", and the final-summary spec agrees.
  - The `decision add` and `parent-review answer` help state the Describe limit.
  - The run-calls spec says the Describe rule holds on a recipe whose scope never closes.

## Self-check

- fix-code-correctness, LOW, landing text, file header and `rule` help say the scope closed: fixed.
- fix-code-consistency 1, LOW, `parent-review answer` help lacks the Describe limit: fixed.
- fix-code-consistency 2, LOW, `decision add` help lacks the Describe limit: fixed.
- fix-code-consistency 3, LOW, `rule` summaries tie the verb to a closed scope: fixed.
- fix-proposal 1, LOW, ruling on an open scope contradicts nearby text and the spec: fixed.

Left as they are: sentences that define a ruling generally as a call made once the scope closed,
in the discussion spec, the parser and landing docs, the burler prompt and the review and darn stencils.
A `--no-change` call at Describe on a recipe whose scope never closes is the one case they do not describe.
Readers treat that ruling the same way.

On a recipe whose scope never closes, `decision add` at Describe is still taken and notifies the agents.
The change did not alter that, and no finding asked for it.

## Disputed

## Deferred

## Handed to the parent

## Rulings
