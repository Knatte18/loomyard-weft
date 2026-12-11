```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (F6, F5, F2's check, F1).

**1. MEDIUM: F6, in the `Run` doc (`internal/boardserve/run.go`) and the Lifecycle paragraph (`internal/boardserve/doc.go`)**

The proposed placement puts the new sentence between the close and the "Only then" sentence, so "Only then" now points at the wrong thing.

The text now reads: "A handler still running then, such as one waiting on the board's write lock, may outlive the lock's release." followed by "Only then does it release the lock so a new server can start" (and "..., and return." in `run.go`). "Only then" now reads as "only after a handler may outlive the release", which is circular. It used to mean "after the requests finish or the connections close". Moving the new sentence after the "Only then" sentence in both files fixes it.

**2. MEDIUM: F5, in the slug rule section of `internal/boardengine/doc.go`**

"An entry with a body renders such a file, and so does a project." claims behaviour the code does not have.

The paragraph is about any slug stored before the file-name rule, which refuses any path separator or any `..` substring. `checkRenders` refuses only what `fsx.PathGuard` refuses (`internal/fsx/fsx.go:23-45`): an empty or absolute path, a drive letter, or a segment equal to `..`. A stored slug such as `a..b` or `a/b` with a body renders `design-a..b.md` or `design-a/b.md`, which passes the guard. Other writes are therefore not refused by `checkRenders` for it.

The reviewer's "as one with a body or a project does" suggested the same, and the rewrite states it outright. The sentence should be limited to a slug that holds a `..` path segment, for example "Such a file comes from the body or project overview of a slug with a `..` segment."

No finding on F2's added `checkRemovedProject` call or on F1's outcome text.

Tool calls:
- `grep` of `func PathGuard` in `internal/fsx`: my context did not show what the render check refuses.
