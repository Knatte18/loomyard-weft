```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set.

1. **MEDIUM. Card 11, step 4 (with step 2): the `agentname`/`shell` deletion is still gated for most tests.**
   - F1's fix asked for that deletion to be unconditional, "as card 19's step 3 makes it for reedcli".
   - The new wording sits inside step 4, which covers only tier0 tests that "drive tmux through a fake".
   - Step 2 still deletes a naming or quoting test only when the first report run lists it as removable.
   - So a test of those rules that uses no fake is still gated, while card 19's step 3 covers "any test of `agentname`'s naming or `shell`'s quoting rules".

2. **LOW. Card 11, step 7: the proof sentence no longer covers every deletion.**
   - It says "The proof that no deleted test was the only holder of a rule is that each report-driven deletion came from the first run's `Removable` set".
   - Step 4 now deletes tests "whatever the report says", on a D2 row, a kept flow or D7. Those deletions are not report-driven, so this proof does not reach them.
   - Step 4 also names no kept row or subtest per deletion. The overview's "redundancy report's command" bullet says a D7 deletion "rests on the kept subtest or row the card names".
   - The commit message could name the holding row or subtest beside each step-4 deletion.

3. **LOW. Overview, opening paragraph: the twin of the card-index line was left as it was.**
   - It still says "last one card per package deletes the narrow tests the redundancy report lists".
   - The index line and card 11 now say card 11 deletes or folds, by the report and D5.

4. **LOW. Card 11, step 4 file list: `windowsize_test.go` is listed as a hit holding tests.**
   - The list is introduced as what the search finds "Beside the support files and the files card 1 deletes".
   - Card 1 moves `TestPinGeometryOptionsLocked`, the file's only test, and says `windowsize_test.go` "stays as a support file".
   - By card 11 it is one of those support files.

5. **LOW. Card 6: "why the rig spans them" lost its antecedent.**
   - The two inserted sentences about `scrubProbeEnv` and `attachedSession` now sit between the pty files and "The overview's `## Shared Decisions` records why the rig spans them".
   - "them" now reads as those two symbols.

Tool calls:
- One grep over cards 02–05 and 15, for references to the changed text (`titlePrimeName` cases, card 11/12, deleted test files). My context did not hold those cards. No inconsistency found there.

No throwaway repository was created.
