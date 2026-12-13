```yaml
lens: fix-code-correctness
outcome: reported
```

Task: I checked the correctness of the change set from the fix round, and found one BLOCKING problem.

**BLOCKING: the F2 block in `internal/landingshed/finalize.go` `landUnderLock` breaks the file-length guard.**
- The added comment and `autorunStop`/`keepOutOfBatches` block take `finalize.go` to 1628 lines (`wc -l`).
- `cmd/lym/filelength_test.go:42` pins it at 1620, and `fileLengthFailures` fails any listed file past its entry (`:86-87`). `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` therefore fails on the committed tree.
- The gate runs did not include `./cmd/lym`, so nothing caught it.
- The ratchet allows a listed file only to shrink (`:25`). Moving the block into a helper in `autorun.go` still leaves the call lines, so `finalize.go` has to give up at least as many lines elsewhere.

I found no other correctness findings. I traced these:
- the `isAutorun` directory match;
- the approval conditions and the `uncompared` clause;
- the under-lock check on the retry, joined-batch and pull-request paths;
- the two new refusals in `autorun-approve`.

I created no throwaway repositories.

Tool calls:
- I grepped `cmd/lym/filelength_test.go` and ran `wc -l finalize.go`, because the ratchet entry and the new length were not in context.
- I read `cmd/lym/filelength_test.go`, because the ratchet's rules were not in context.
