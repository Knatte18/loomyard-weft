---
round: 3
focus:
    - "Test size: from `git diff --numstat 46cdb70385dec374d51b6f815bed620518d5c870..HEAD`, do the `_test.go` files of internal/fabricengine, internal/fabriccore and internal/fabriccli each, and together, meet the decision record's added entry that the restructure cuts fabric's test code rather than only moving it?"
    - "Cut tests: for every test, row, assertion or helper the range's commits delete from those three packages, including the latest fix commits, does a remaining test hold the same behaviour no looser, or does the added entry license the deletion? Check the commit messages' claims of which test holds each one."
    - "Handed-over run: in internal/fabricengine/replay.go, `withoutFinalizeEntered` conditions on `how != EndedHandedOver`. Does any test fail if that condition is dropped, given local state that reads as past Finalize?"
    - "Merge reasons: is `pinnedMergeReasons` in mergevocab_test.go checked against the constants declared in internal/fabriccore/mergereasons.go, so that a new reason cannot escape the side-free and path-free checks of `TestMergeVocabulary_GuardReasonSetIsClosedAndSideFree`?"
    - "Shared state in serial tests: do the not-parallel comments on tests the range adds or changes, `TestTakeOverRun` in internal/fabricengine/takeoverrun_integration_test.go among them, name all the process-global state each test touches, including seams installed by its fixture builders?"
---
