```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round-2 fix (commit 7a221524e and the edit to `_lym/landing/summary.md`). It changes only doc comments and prose, so there are no changed branches, callers or tests to run through.

- **LOW**: `docs/gate-farm.md`, copy-back paragraph, "A write to a git-ignored path neither comes back nor shows in that stderr line, while a run with `--host local` leaves it in the worktree."
  - "That stderr line" has no clear antecedent. The line that reports dropped files is introduced only in the next sentence ("A stderr line, also a cause of the call, names or counts what was dropped"), so "that" points back to the copied-back line.
  - The next sentence also says the line names or counts "what was dropped", straight after a sentence about a dropped write it does not name.
  - The review's fix asked for "the dropped line". Moving the new sentence after the dropped-line and unknown-line sentences would settle both points.

What holds:
- The stated bound matches the code. `UntrackedFiles` (`internal/gaterun/strayfiles.go:22`) lists with `ls-files --others --exclude-standard`, so ignored paths are neither listed nor counted.
- The command in the summary names three tests that exist, each gated by `tiergate.Require(t, 1)`, so `--tier 1` is the right call.

Tool calls:
1. Grep for the three test names and `UntrackedFiles`: my context lacked both. It named the wrong source file, and I wrongly prefixed it with a `cd` into the worktree, which the rules forbid.
2. Grep for the build tag and `UntrackedFiles`: my context lacked the function's body.
3. Read of the test file header and the three test openings: my context lacked their tier gating.

No throwaway repositories were created.
