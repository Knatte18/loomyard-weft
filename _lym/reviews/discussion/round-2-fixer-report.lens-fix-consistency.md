```yaml
lens: fix-consistency
outcome: reported
```

Restating my task: fix-consistency lens. I checked whether the decisions, criteria and cross-references that the round-2 fix touches still agree with the changed text.

1. **MEDIUM.** D14's new promote rule conflicts with D14's own bundle step.
   - Changed text: D14, "It promotes a note only when its `issues` are the ones the latest `[dobby triage]` line for it names; a note whose `issues` have grown since waits for the line that lists it again."
   - Problem: the bundle step that follows has the orch fold the other notes into the kept note with `lym board merge` and then promote the kept note. That merge adds the folded notes' issue numbers to the kept note's `issues`. The kept note then never matches its latest triage line, so the rule blocks every bundle.
   - Twin left unchanged: D13's new re-read now picks up this merged note, because its `issues` grew. D13 says nothing about growth from the orch's own merge, and the D14 bullet and its Review criterion were not reconciled with the bundle.
   - Evidence: D14's bullets "It bundles notes of the same package into one task: it keeps one, folds the others into it with `lym board merge`, and promotes the kept note". Also D13: "re-reads every mailed note whose `issues` have grown since".

2. **LOW.** Inside D13, "each note is mailed once" contradicts the new re-listing.
   - Changed text: D13, "a send that finds no orch strand leaves it out of the set, owed to the next tick, and each note is mailed once."
   - Problem: the next lines in the same change say a `[dobby triage]` line lists a mailed note again when its `issues` grow.
   - Twin left unchanged: AC D13 keeps "a restarted dobby does not mail a note again", which can be read against the new re-listing row.
   - Evidence: D13, "posts a `[dobby triage]` line listing the note again".

3. **LOW.** D10's stencil outcome rules don't cover the new import refusal from D15.
   - Changed text: D15, the guard "refuses from that strand a `lym board intake import` whose `into` names an entry of kind task, naming a new note as the way forward".
   - Problem: D10 says the stencil carries the fork's fold rules "with the same conditions". Those rules turn only a run-held refusal into a new note. Nothing states that a fold the guard refuses because the target is a task becomes a new note.
   - Evidence: D10, "a new note, a fold, a close as noise or a close as already fixed, with the same conditions"; contracts/orchrole/role-intake.md:40, "a fold the board refuses because the entry is run-held becomes a new note".

No further tool calls made.
