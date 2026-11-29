```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches for each finding whose premise is a set.

Findings left unchecked: none.

no findings

One search over the tracked tree, `_lym` excluded, covered these:
- **F1:** the waiting line has one logging site, `internal/kwinplace/flow.go:168`.
- **F2:** the old reason string is gone. Its one test expectation is updated, and the other descriptions of the absent bound (`flow.go:78`, `doc.go:32`, the `parentwait.go` comment) agree with the new behaviour.
- **F3:** the only other `parentDeadline` clause is in `placeLocked` (`flow.go:265`). It is a different guard, and F3 does not cover it.
- **F4:** the give-up line has one emitting site, and the new subtest checks it.

Tool calls:
1. `git grep` for the parent-wait wording with `':!_lym'`: failed on pathspec syntax and read nothing. My context lacked a tree-wide list of these sites.
2. The same `git grep` with `':(exclude)_lym'`: read every tracked mention of the parent wait and absent bound. My context only held a narrower search over the `.go` and `.md` files.
