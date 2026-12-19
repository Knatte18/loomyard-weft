```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals behind the findings fixed as proposed (F1 to F5).

no findings

- F1: the new row reaches `validateWrite` through `PromoteWithDeps`, and it failed with that call removed.
- F2: the added `kind == "mail"` assertion failed with the `kind` key dropped, though the key is rendered in `cli.go`, not `verbs.go` as the review said.
- F3: deleting `refOf` and `boardEntryAt` orphans nothing, since `mustGetEntry` and the rig's other helpers still have callers.
- F4: `newTestBoard`'s config matches the one `newRenameBoard` built apart from the clock, and the guarded run over `boardengine` passed.
- F5: the builders moved into `boardcli/rig_test.go` without a behaviour change, and the guarded run over `boardcli` passed.

Calls made:
- One `grep` over `internal/boardengine` test files for callers of `mustGetEntry`, `commitCount`, `boardLedgerEntry` and `dirtyBoardFile`; my context did not show whether deleting `boardEntryAt` left `mustGetEntry` unused.

I created no throwaway repositories.
