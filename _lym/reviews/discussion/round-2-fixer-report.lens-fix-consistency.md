```yaml
lens: fix-consistency
outcome: reported
```

Task: check, through the fix-consistency lens, that the round-2 change set agrees with its sibling decisions, criteria and cross-references.

**MEDIUM — D7's new intake sentence contradicts D6's `operator` branch, which was left unchanged**
- Changed text: D7, "With `intake@full: operator` the timer does nothing and mails no one, as the timer does today where the cell gives lym no step."
- What is wrong: D6 still states without exception that on an `operator` verdict "it mails the orch the item with the instruction to put it to the operator". D7 now makes an exception for the intake timer that D6 does not name. The review's F6 issue cites this exact D6 branch ("D6's `operator` branch would also mail the orch at each interval"), but the fix changed only D7.
- Evidence: D6's verdict list, the `operator` bullet; the new D7 sentence.

**LOW — D7's list of outcomes lacks the new "every note left out" drop**
- Changed text: D6, "So does a triage start that leaves out every note of the line (D8)." D8, "A module line with no note left is dropped and not mailed to the orch, since the next board read no longer covers those notes."
- What is wrong: D7's list of outcomes still names only "dropped because an agent runs, or a mail to the orch that failed: the notes stay fresh and the dobby lines them again". The new drop case is missing from that list, which is what sets the triage memory.
- The two new sentences also differ on what happens next. D6 says the notes are lined again. D8 says the next read no longer covers them.

**LOW — the record's field list was not updated for the new marks**
- Changed text: D8's new "The record has an end" rules. They add a mark that the hand-on was mailed and a mark that the record was ended before the strand stops.
- What is wrong: D8's sentence listing what the triage record carries ("the strand's GUID and name, … each note's waits, and the owed hand-on once the agent ended") names neither mark.

**LOW — D8's way forward is attached to a refusal the new worktree-level refusal now pre-empts**
- Changed text: D8's bound, "it refuses where the worktree's own level does not run the module" and "It refuses only when no note is left, so an orch or the operator who calls it at `halts`, where every note's cell fails, gets a refusal whose way forward is to take the notes to tasks by hand."
- What is wrong: a caller in a worktree at `halts` now hits the worktree-level refusal first, and that refusal has no stated way forward. The "no note left" refusal at `halts` is reached only when a note's own level reads `halts` under a worktree at `full`.
- The D8 boardcli criterion pins both refusals but neither way forward.

**LOW — two passages still say "every other round" goes to the parent, without the continue-first qualification**
- Changed text: D2's arbiter bullet, "it hands a round to the run's parent only once that continue is spent or refused". The D2, D3 criterion, "goes to the parent once the segment's one continue is spent".
- What is wrong:
  - D2's Rationale ("the hand-on of every other escalated round") and the support log's Q5 ("hands every other to the parent (D2)") still state the old, unqualified rule.
  - The criterion says "spent", while D2 says "spent or refused".

Tool calls: none beyond my inherited context.
Throwaway repositories created: none.
