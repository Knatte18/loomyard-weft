verdict: fixed

## Parent changes

## Fixes

- dc5532c2e — fixes TestCLIForm_EveryCommand and TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, both caused by the task branch's own help additions, not by the merge. Each board write verb's Long help had a sentence about the warning a saved write adds when its board files fail to write. That pushed `lym board upsert` (2037 bytes) and `lym board intake import` (2020 bytes) past the 2000-byte Long cap, and internal/boardcli/cli.go to 1538 lines, over its ratchet of 1531. The sentences are removed from every verb's help. internal/boardcli/doc.go already states the warning and names every verb that adds it. cli.go is now 1529 lines and its ratchet entry is lowered to 1529, which tightens the check. A tier 2 gate run on ./cmd/lym and ./internal/boardcli passed 841 of 841.
