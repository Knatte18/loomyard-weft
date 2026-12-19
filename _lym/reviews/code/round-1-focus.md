---
round: 1
focus:
  - "`mergeUsage` in `internal/shuttleengine/claudeengine/accountstore.go` drops a stored window only once its reset is at or before the reading's latest `ReadAt`, while the record's Scope says to drop it when a fresh reading carries no five-hour window. Settle whether that condition delivers the goal, including for the pick and the fallback cap while a lacked window's reset is still ahead, and whether any departure is stated where the rubric asks for it."
  - "Every source of a reading that reaches `mergeUsage` (the usage answer through `parseUsageAnswer` in `selfreading.go`, and any other writer): settle which of them can lack a window the plan still has, or carry no window at all, and what the record, the forecast and the account listing then show. The record's `Where to look` names a null window as a second cause of a missing one."
  - "Readers of the stored windows and of the `Absent`/`lacking` state outside the merge: settle whether each behaves correctly once a window can disappear from a record, including a record left with no window, usage samples or other state keyed to the dropped window, and a record already stale on disk before this change."
  - "The changed prose on absent windows (`doc.go`, `forecast.go`, `accountkeeper.go`, `beammodes.go`, the `mergeUsage` comment): settle whether each matches the code's actual behaviour and the comment conventions, and whether any other statement of the old rule was left unchanged."
  - "`TestMergeUsage` in `accountstore_test.go`: settle whether the cases pin the drop condition's boundary and the reading that rereads or lacks every window."
  - "The second commit (`writeExecutable` under `syscall.ForkLock` and its new use in `hookcmd_integration_test.go`): settle whether it belongs in this task's scope, whether its commit message states what it must, and whether the fix addresses the cause of the busy-file failure, including other stub writers with the same exposure."
---

Seed focus from the decision record and a first look at the committed diff. No findings are judged here.
