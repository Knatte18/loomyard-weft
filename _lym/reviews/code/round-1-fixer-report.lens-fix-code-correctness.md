```yaml
lens: fix-code-correctness
outcome: reported
```

Task: code-correctness check of the fix (changed doc comments and rule texts; no behaviour changed, no tests added).

**LOW**, `pattern/PATTERN-fabric-core.md` ("which runs the gate or the guard that `PATTERN-fabric-boundary` names for it"): the boundary file names no guard for any particular primitive or action. It lists the accepted kinds of guard and says each primitive's doc comment names its own (`pattern/PATTERN-fabric-boundary.md`, "Each such primitive meets a guard of its own... and its doc comment names that guard" and the list after it). A reader looking there for "the guard named for it" finds none. Wording such as "or a guard of one of the kinds `PATTERN-fabric-boundary` lists" matches the text.

Nothing else found:
- `unstageTree`: both callers satisfy the new comment. `addanchor.go:78` holds the write lock, and `forkrecords.go:42` runs on a just-added, no-checkout worktree.
- `removeStageDir`: `Close` and `SweepHostStageDirs` hold the lock, and `makeStageDir` calls it on a directory it made after failing to take the lock.
- `removeStageIndex`: its one caller, `copyIndex`, runs under the `HostGit` stage lock.
- `removeTentFile`: an absent file returns nil, and any other open error is returned before the remove. Both callers pass a git dir the host resolved (`removeMergeState`'s `gitDir`, and `weftGitDir` through `mergeStatePath`).
- `doc.go` ("either runs the gate or meets a guard its doc comment names"): the ungated executors I listed from `destroy.go` state a guard or precondition in their comments.

Tool calls (1 of 6):
- An `awk` listing of `destroy.go` executors with their doc comments, plus a `grep` for `weftGitDir`: my context held only spans of `destroy.go` and not that resolver.

No throwaway repositories created.
