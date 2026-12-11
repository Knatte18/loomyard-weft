```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-2 F1 change set agrees with the sibling decisions, criteria and cross-references in the decision record and support log.

- **LOW**, D2 against the new D4 start bullet.
  - D2 still describes the copy function's inputs only in `Land`'s terms. The function takes "the friction and hub directory paths" and writes into "the hub friction directory's run subdirectory for the slug", and it "first removes leftover temp-named files in the slug's run subdirectory".
  - D4 now calls the same function with a different source and destination: "from the slug's run subdirectory into the attempt directory".
  - D2's signature was not widened to match, so it never says the destination root is a parameter. D4 also never says what the dobby passes for the skip-names list and the rename callback that D2 says the function takes.
  - The two uses can be reconciled, since the destination is a root plus a slug and the skip list is empty for the dobby. But a reader of D2 alone sees a function tied to the hub directory.
- **LOW**, the new Constraints bullet. It says "the hub friction lock and its polling wait stay in its callers, `battenshed`'s `Land` and the dobby step". That reads as if both callers poll. D4 says the dobby "takes the hub friction directory's lock without waiting", and only D2's hand-off polls. The claim holds per caller but blurs that difference. The new D2 sentence ("the hub friction lock and its wait stay in its callers") has the same blur, more mildly.

The rest of the change set agrees with its surroundings:
- D2's lock text agrees with D4's lock scope ("copying and deleting notes"), which already put the copy under the dobby's lock.
- Criterion 3's "copies in an attempt directory" still holds.
- The Constraints run-records bullet now covers both writers.
- The support-log Round 2 entry matches the edits.

No further tool calls were made, and no throwaway repository was created.
