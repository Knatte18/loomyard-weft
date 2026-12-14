```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposed changes as the fixer carried them out.

**LOW: `pattern/PATTERN-fabric-core.md:45-46`** ("which runs the gate or the guard that `PATTERN-fabric-boundary` names for it", the F5 proposal taken word for word).
`PATTERN-fabric-boundary` names no guard for any particular action or executor. It lists the kinds of guard ("The guard is one of these:") and says each primitive's "doc comment names that guard". A reader looking there for the guard of a given action finds none. Wording that holds: "which runs the gate, or a guard of a kind `PATTERN-fabric-boundary` lists, named in the primitive's doc comment". The new `doc.go` sentence already says this correctly.

I built no breaking case for the F1–F4 proposals.

Outside this lens's scope, for text the fix did not touch: `deleteSeededBoard` and `restoreSeededRecordsBranch` delete a branch on origin with no gate, which the unchanged "Every executor of such a deletion checks" bullet, with its three exceptions, does not allow for.

Tool calls:
1. An `awk` listing of the primitive call sites and doc comments in `destroy.go`, to test whether every executor runs the gate or names a guard. My context held only parts of the file.

No throwaway repository was created.
