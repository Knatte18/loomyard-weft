```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F1, F2 and F6's site searches (the findings whose premise is a set) and check the fix covers every member.

**F1.** `branchExists` now has two callers, `add.go:415` and `checkout.go:108`. No finding.

**F6.** The remaining `Unwrap() []error` assertions are at `executor.go:123`, `pushclassified.go:78`, `pushanchored.go:70` and `snapshotread.go:155`. `snapshotread.go:155` is the new `errorParts`, so the fix covers it. I did not read the other three; they are outside the reader's `readFields`.

**F2, MEDIUM.** The fix covers every listed site. These unlisted ones are still open, and I did not read their callers.
- `clone.go:353` (`RefSHA`) and `clone.go:382` (`BranchExists`) open their own `gitrepo.New` handle, and `clone.go:297` does the same with `HeadRef`. The summary lists clone among the verbs moved onto the reader, so their field reads may still bypass `reader.repo`.
- `remove.go:880` (`RefSHA`) and `remove.go:902` (`BranchExists`) open their own handle in code that looks like it feeds `RemoveFacts`, which would make them field reads.
- `cleanup.go:254`, `checkout.go:285` and `reconcile.go:416` call `readBranch`. They run in a pre-rule read, a runner and the missing-weft runner, so they are probably correctly left alone.

**F2, LOW.** The remaining `FetchWithArgs` calls in `add.go:675`, `add.go:770`, `remoteteardown.go:285` and `remoteteardown.go:336` open their own handle. They sit in runners, or are fetch side effects of a read, which the review said to leave alone. One inconsistency: `remoteteardown.go:317` now uses `reads.repo` for its fetch while `285` and `336` in the same file do not.

Calls made, none creating a throwaway repository:
1. A combined grep over the engine for `gitrepo.New(`, `localBranchTip(`, `readBranch(`, `.branchExists(` and `Unwrap() []error`, to rerun the F1, F2 and F6 searches. My context held only the review's named sites, not the full set.
