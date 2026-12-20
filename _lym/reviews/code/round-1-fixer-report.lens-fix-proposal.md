```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1 option a, F2 untracked-link exemption, F3 `t.Cleanup`).

**MEDIUM: the F2 exemption in `Clean` (`internal/fabricengine/warpclean.go`, `withoutUntrackedRecordsLinks`) moves the halt for `_lym`, `.scratch` and `_extra` to a later gate.**
- **Case:** the exclude line for `_lym` is missing. Preflight now passes. The first `verifytree.DirtyPaths` gate (clean gate, verify gate, `Verify`) still reports `?? _lym`.
- **Why it is worse than refusing up front:** the finding there is `UncommittedFindings`: "Commit each one that belongs to the change, delete the rest". An agent mid-run would be told to commit or delete lym's own junction.
- **What F1 covers:** its `junction.go` change keeps only `.lym`'s line for real directories. It does nothing for a missing `_lym` line. Sibling unwires already keep the lines of linked junctions and of present `.scratch` entries, so this case needs a line lost some other way, such as a hand edit.
- **Options:** the review's other F2 option (refuse at Preflight and name the missing line) avoids this. Re-seeding the lines would too.
- **Summary wording:** the `_lym/landing/summary.md` bullet "This removes the cause for the checks that read a plain `git status` later in a run" is true of the `.lym` sibling-unwire cause only. Nothing there says later gates still count the other links.

**LOW: the F2 exemption misses any path that git quotes.**
- **Cause:** it matches `?? &lt;rel&gt;` lines as text, and `git status --porcelain` prints `?? "back end/_lym"` for a path with a space (reproduced). `path.Dir` of the quoted string never equals the anchor, so the line stays.
- **Effect:** with a subpath anchor or junction name containing a space (or non-ASCII characters, under the default `core.quotePath`), Preflight still refuses. This contradicts the new `Clean` doc sentence "The warp check also ignores an untracked link at the anchor".
- **Contrast:** the `.lym` pathspec exemption is unaffected. Reading the status with `-z` would close the gap.

F1 option (a) and F3: no breakage found. The other exclude-line strippers go through the same sibling census, and the `t.Cleanup` restore runs at the end of the step that stripped the file.

Tool calls (1 of 6):
- A throwaway repository, `.scratch/gitcheck-fix-proposal`, created and removed: how porcelain prints a spaced path, which my context did not show.
