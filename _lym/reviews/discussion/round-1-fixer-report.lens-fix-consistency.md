```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens. I checked whether the changed text agrees with the decision record's other decisions, criteria, risks and the support log.

1. **MEDIUM: D2 and D4 disagree on what the friction lock covers.**
   - D2 says the hand-off waits on a lock "which the dobby holds only for file work (D4)".
   - D4 says "The lock covers reading and writing the record and the retry state, copying and deleting notes, and stopping a settled strand".
   - So D4 also holds the lock while it stops a strand, which is not file work. D2's description of the lock, and the 10-minute wait it implies, does not match its sibling.

2. **MEDIUM: D1's new Rationale contradicts the first Open risks line.**
   - D1 now says: "an old loom driver runs the old reflection, which archives its notes, so `Land` hands nothing on twice."
   - The first Open risks bullet, left unchanged, says: "A run whose old-binary reflection was live or killed after filing when the new binary landed can have the same notes copied by its `Land` and filed twice, once."
   - D1 says a live old reflection is never handed on twice; the risk says it can be.
   - One of them needs narrowing. D1's claim holds only for an old reflection that finishes and archives, not for one killed after filing.

3. **LOW: Open risks were not updated for the starter-owns rule.**
   - D4 now says a dobby that is not the starter "never stops, extends or clears that reflection while that worktree exists".
   - The unchanged Open risks bullet only covers "A machine whose dobbies are all down".
   - It misses the new case: the starter's dobby is down but its worktree is present. The reflection then stays in flight for every dobby on the machine, and no new one starts, until the starter's dobby returns.

4. **LOW: The Scope bullet and the D6 predicate disagree.**
   - The Scope "In" bullet still says "no window reopen once that row has run".
   - D6's predicate now reads the current row only, and a run sent back by a goto gets its window reopened.
   - "Once that row has run" reads as the history clause the fix dropped.

5. **LOW: The new support-log entry points at a round that does not exist.**
   - The Round 1 entry says the change is "reversing round 0's existing-paths 2".
   - The log has no round 0. That item is under "Turn 3 — lens review" ("existing-paths 2, `lym machine start` reopens the window: fixed, D6's one predicate is read there too.").

6. **LOW: Scope still names only the covered-notes record for the dobby step.**
   - Scope still reads "A dobby step that starts, settles and times out the reflection agent, with its own covered-notes record."
   - D3 and D4 now add a retry state beside the record, which Scope does not mention.

I created no throwaway repositories and made no further tool calls.
