```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set to cards 10, 11 and the overview.

1. **MEDIUM.** Card 11, step 4 (`TestMain` is no test) against the unchanged step 6 ("Delete … every test file left with no test function").
   - The new sentence says `TestMain` is not a test, so step 6 read literally deletes `testmain_test.go`, whose only function is `TestMain`.
   - That file runs the package's tests under tmux isolation through `testmain.Main`, so deleting it breaks the isolation the acceptance criteria's guards check.
   - Step 4 now moves or deletes many more files' tests, so step 6 is applied widely. It needs to except `testmain_test.go` and the support files (`faketmux_test.go`, `enginefixture_helper_test.go`, `tmuxfloor_helper_test.go`, the rig files), which the overview's "One rig per package" says stay.

I found no other disagreement. Card 10's destination list, parallel list, serial companion and doc-comment state agree with each other and with both overview mentions of `TestShowToggleOutcome`. Card 11's steps 1-5, its opening paragraph, the citation grep and the overview's opening paragraph agree with the widened step 4.

Tool calls: none; my context held everything the lens needed. I created no throwaway repository.
