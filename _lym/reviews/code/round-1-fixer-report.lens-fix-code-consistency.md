```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's whole set.

**Sets left unchecked:**
- F4: I did not diff the whole range again for other departures the change description leaves out.
- F5: I listed the range's trailers, but did not diff every base test for loosened checks that have no trailer.

**Findings**

1. **LOW.** Changed text: `internal/loomcli/readsfamily_landing_test.go`, the `CommitRecord…` step (`prDeps := deps.PullRequest` with a Finalize run status).
   - The figures in `_lym/landing/summary.md` may no longer match the head.
   - The step used to inject `skip` returning true, with no I/O. It now runs the production `skipsCheck` before each commit and push. That calls `IsPrimeWorktree` → `PrimeName` → `List(l.AnchorPath())` (`internal/fabricengine/worktreelist.go:111-112`), which I infer runs git; I did not read `List`.
   - The summary says "Every after figure is from this branch's head" and gives reads 847 and whole package 8,878. Both would likely rise by a few calls, well within the 1,100 bar. I did not measure it.

**Checked, not findings**
- `internal/fabriccli/anchordeps.go`, `queueBackstop`, keeps the same pruned-commit rule inline as `HeldCommitRead`. It also keeps the upstream branches that had already moved to loomcore on the loom side. It is another module's wiring, outside F3's landing wiring, and nothing there became stale.
- F3: `landingdeps.go` has other fail-open fallbacks (an unreadable origin URL reads as none, a failed lock listing as none held). Neither sorts a failure by its kind, as the two moved rules do.
- No non-`_lym` reference to the old `landingdeps.go` line count turned up in the search of `docs`, `internal` and `cmd`. The "1,166" hits under `docs/research` are unrelated figures.

I created no throwaway repositories.

**Tool calls (6)**
- `anchordeps.go` span and a grep for failure-kind conditions in the wiring files: sibling rules were not in context.
- `git grep` for `1,166`, `pullRequestDepsGuardedBy` and docs references: it failed on a bad pathspec, but its markdown half returned only unrelated research docs.
- `git log` trailers over the range: context held only one commit's trailers.
- `landingdeps.go:772-790` and a grep for the stale count: that span was beyond what had been read.
- `IsPrimeWorktree` body: it was not in context.
- `PrimeName` body: it was not in context.
