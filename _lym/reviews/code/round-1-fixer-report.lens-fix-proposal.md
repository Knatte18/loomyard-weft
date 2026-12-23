```yaml
lens: fix-proposal
outcome: reported
```

Task: check the reviewer's proposals that the fix carried out, looking for cases where a proposal itself is wrong.

Proposals challenged: F1–F10.

1. **MEDIUM**: `internal/fabriccli/addpushsync_integration_test.go`, step `BypassPushAdvancesBothUpstreamsAndPointsTheTraceSinkAtItsHub` (F7: the added `bypass.txt` commit on `prime` and the comment "With an unpushed commit on each side").
   - The step now requires a child push given the prime as `--warp-path` to push the prime's code branch. The product says that branch is never pushed.
   - The `push` help text in `weft_verbs.go` says "In the hub's prime only the records side is pushed, because the prime's code branch is the operator's parent branch".
   - `pushanchored.go:269` owes the code side only `if !isPrime`, so production never hands the child the prime's code path.
   - The next step, `PrimePushReportsItsUnpushedCodeBranchAndPushesRecords`, asserts "the prime's code side is never pushed".
   - A later guard that refuses the prime's code side in `coalescePushSides` would be correct, and it would fail this test.
   - F7's own fallback avoids this: drive the bypass over the `beam` pair, with its code and records worktrees, after `AddParentForksFromThePair`. F7 set that fallback only for the case where a prime check exists, but the reachability point holds without one.

2. **LOW**: `_lym/landing/summary.md`, removed-steps row "`TestCommand_Anchor`: the child's `commit` and `merge` after its parent's move…" (F1 and F8).
   - The cover column says only "`TestChangeAnchor` holds the wait over fakes; the child's kept anchor is still asserted". Neither clause says what covers the removed `commit` and `merge`, or why they need nothing.
   - The base step also asserted that the parent's merge of the child left the parent's committed marker at `sub` and its anchor at `sub`. That is a record check, and the row does not name it as lost.

I built no breaking case for the other proposals (F2–F6, F9, F10). No throwaway repositories were created.

Calls made:
- grep for `warp-path` and the prime-code rule in `weft_verbs.go` and `pushanchored.go`: my context lacked the product's stated rule.
- `git show` of the base `anchor_integration_test.go` child step: the base version of that file was not in my context.
- `sed` and grep over `weft_verbs.go` and the `WarpPath` writers: my context lacked who hands the push child a code path.
