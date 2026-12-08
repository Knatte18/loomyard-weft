Task: challenge the reviewer's proposals the fixer carried out (F1 to F8), as the fix-proposal lens.

No findings.

What I tried against each proposal:
- **F1, a merge commit on a true-merge chain.** I looked for a case where moving the lone leader's entry `TaskHead` to the merged head goes wrong:
  - `BuildLandingChain` merges a head that already holds the base cleanly, and `HoldsWork(base, head)` is false.
  - `landPrefix`'s `MarkMember.TaskHead` and `SetLanded` use the same updated head, so they stay consistent.
  - `Join` keeps `JoinedAt` and the standing outcome, so queue order and failed or conflict outcomes are unchanged.
  - A later failed lone gate's `keepOutOfBatches` sets the failed outcome at the current head, which also agrees.
  - `TrueMerge` landing commits get the merged head as second parent, which is a valid merge.
- **F1, failure paths.** No failure path leaves a wrong entry. A failed read or write turns the watch off and keeps the gate's mark, and an entry that is never updated behaves as before the change.
- **F2.** The proposed phase fails with the `joined` guard removed. The fixer's red-check showed no completed gate and the joining run not landed.
- **F3.** The trailer is the last paragraph of 95a93d7bb, so git parses it as a trailer.
- **F4.** The wording sits under a rule that lists unbounded waits as loops with no deadline of their own. The batch wait entry already has that tension, so the new text makes nothing worse.
- **F5 to F8.** Each changed doc line matches the code. A gate after a merge-in-required retry is not the first after a take, and it runs unmarked as the new F5 text says.

Tool calls:
1. `sed` of `pattern/PATTERN-daemon-wakeups.md` lines 1–19 and `git show` of 95a93d7bb's message: my context lacked the back-off rule's own text and the committed trailer.

Throwaway repositories created: none.
