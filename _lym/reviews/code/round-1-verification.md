---
round: 1
entries:
  - key: verify-sites-without-parent-merge
    status: closed
    finding: F1
    reason: "d8598db59 and 6adfe6c4f: websterengine/verifygate.go failBudget and weaverengine/verify.go haltOnBudget merge once, conflict-free, wired by parentMergeOf in the implementer entries; batch gate and PR-Review halt per ruling parent-a14253; the marked-scope guard run judges no costs; landing/summary.md does not state the Finalize case the finding asked it to"
  - key: test-stand-in-for-parent-merge
    status: closed
    finding: F2
    reason: "f4cd30eee removes the hand-written mergeParent closure from loomshed; TestVerifyGateEntry_MergesTheParentForItsCostBaselines drives the recipe's verify gate entry and real MergeParentIntoWork over a real task and parent pair, with the refusal made by an uncommitted file"
---
