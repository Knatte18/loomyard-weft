```yaml
lens: fix-affected-set
outcome: reported
```

no findings

F1: the only test outside fabric that asserts the no-pair error is the one the fix changed. The `adoptcli` and `idecli` hits for "no pair worktree" are unrelated messages. Nothing else in the repository asserts the refusal's reason or way-forward text, apart from the core's own table row.

F2: the one construction of `OriginTargetFacts` outside tests is `originTargets` in `internal/fabricengine/originreconcile.go`, and the fix initialises and fills `UnreadMarkers` there. The test fixture does not set the map, which is safe because reading a nil map yields false. `DetachedBranches` has no other readers or writers.

F3: its premise is not a set, so I did not search for it. I left no finding unchecked.

Calls made (2, of 6 allowed):
- A grep for "no pair worktree", `DetachedBranches`, `UnreadMarkers` and `OriginTargetFacts{`: my context did not hold repository-wide search results.
- A grep for the refusal's reason and way-forward strings: it covers assertions that use text other than the substring "no pair worktree".

No throwaway repositories created.
