```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals that the fixer carried out as proposed (F2, F4, F5, F6, F7, F8).

- **LOW**, `docs/benchmarks/running-tests.md:9` (F2's added sentence, "`tier5` is the one exception: release tests, which need what `tier1` needs…"): the same section still says the opposite of `tier5`.
  - Line 29 reads "Further opt-in tiers exist alongside `integration`, each gating a distinct kind of live substrate rather than widening `integration` itself", and `tier5` is a bullet in that list.
  - The new line 10 says `tier5` needs what `tier1` needs, so it gates no distinct substrate.
  - The proposal edited only line 9 and missed this sibling.

No other case found against F4, F5, F6, F7 or F8. No throwaway repositories created.

Tool calls:
1. Grepped `internal/farmlive` for tmux use and listed its log, to test F2's "needs what `tier1` needs". My context did not hold those test files.
2. Ran `git show ee115404a` on `internal/farmlive` to find which tests were `tier2` before the move. My context did not hold that diff.
