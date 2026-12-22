# Guard failures: left unfixed, no change made

## Left

`TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym`) still fails on
`internal/lymtemp.SessionDir` and `internal/lymtemp.writeSessionOwner`.

- **Not caused by this branch.**
  `50a312b15` ("Remove the tent around the code lym runs in a worktree") removed `SessionDir`'s last production caller.
  `internal/lymtemp` is identical at `77ef2fb2f` and HEAD, and `77ef2fb2f` has no caller either.
  I infer that `main` fails the same way; I did not run the guard there.
- **Why left.**
  The decision record says "Change nothing else: no clean-up, no rewording, no new test."
  Its "Added after Discussion" entry allows only the comment-line fixes.
  Clearing the guard means removing or moving another task's production code and changing `TestSessionDir` and
  `TestSessionDir_OwnedByADeadRunDirectory` in `internal/lymtemp/root_unix_test.go`.
  Its "Done when: Every gate passes" cannot hold together with that limit, so this needs the parent's choice.
- **The ways to clear it.**
  1. Delete `SessionDir` and `writeSessionOwner`, keeping the sweep of session directories already on disk,
     and give the sweep's tests their own setup of those directories.
     This can be done on this branch if the decision is widened, or as a separate task on `main`.
  2. Add allowlist entries in `cmd/lym/testonlycode_linux_test.go`.
     I advise against it: the allowlist is for helpers other packages' tests share and for callers not yet written,
     and neither applies.

## Checks

- `lym gate test --gate darn-guards`: fails on the two findings above only.
- `lym gate test --gate darn-write`: passes (tier1: 0 failed; 2 tests skipped because a program or host capability is missing).
  It does not run `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, which the branch's diff edits, and I did not run it.
