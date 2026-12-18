```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (the fix-proposal lens).

- **LOW**, `_lym/landing/summary.md`, the new `## Not run` section (F4's proposed text): it says the latest passing verify call did not run `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, but the fix's own passing `lym gate test --guards … ./cmd/lym` call did run it. That call came after the review and the ratchet-entry change.
  - Evidence: `/home/knatte/Code/loomyard-LYMHUB/_bolt/.lym/gate/runs/20261218T181215Z-tier0-195978.log:849` reads `--- PASS: TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet (0.01s)`.
  - A merge reader would take the changed test as unexercised. The section is wrong if a `lym gate test` call counts as a "verify call". I did not establish whether only the run's own verify step counts.

I built no breaking case for the other proposals:
- **F1:** the clear sits in the blocked persist, so a cancel or a failed persist keeps the pause. Both parent-lock paths, `Finalize` and `DependencyAwait`, carry the flag.
- **F5:** `OnWait` runs on the first attempt before `Paused` is read (`internal/parentlock/acquire.go`), so an empty holder slug does mean a queue wait.
- **F2, F3, F6:** the wording matches the code.

Tool calls (1 of 6):
- Read `internal/parentlock/acquire.go` and searched the first gate run's tier0 log for the file-length test. My context held neither the wait loop's call order nor which tests that run executed.

I created no throwaway repositories.
