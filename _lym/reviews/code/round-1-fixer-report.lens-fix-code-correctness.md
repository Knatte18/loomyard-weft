```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code this fix changed. One finding, LOW.

**LOW — `internal/sourceformat/step.go`, `putBack` on a `StageAndCommit` error**
- **Summary:** if the commit lands but the SHA read after it fails, `putBack` leaves a dirty worktree. The code before the fix left it clean.
- **Evidence:** `internal/gitrepo/gitrepo.go:172-180` runs `git commit` and then `r.CurrentSHA()`. A failure of the latter returns `("", false, err)` with the commit already in HEAD.
- **Run-through:** `putBack` writes the original bytes, then `UnstagePaths` resets the index to the new, formatted HEAD. `a.go` then shows ` M`, and the next verify gate fails on it. This contradicts the new doc line "A rewrite that is not committed is put back".
- **Reach:** very unlikely, since it needs HEAD to be unreadable right after a successful commit.
- **Possible change:** put the files back only while HEAD's tree still equals `from`.

I found nothing else wrong:
- **`Format`:** the testdata skip applies only to `go-format`, and `originals` holds every file that can appear in `Rewritten`.
- **Wrappers:** a merge-base error, a step error and a post error each behave as documented. Stuck and error verdicts pass through unformatted. A parent notice is far under the 64 KiB body limit, and control characters are refused only for injects, not posts.
- **Signature callers:** `formatStepOf`, `entries_gate.go`, `formatWhenDone` and `envkit` all match.
- **New tests:** the parent's red-check runs showed each one failing with its code broken.

Throwaway repositories created: none.

Tool calls:
1. Grep of `internal/orchcli` and creel for the parent notice's size limits; my context lacked `NotifyParent`'s posting rules.
2. Read of `postNotice` and the creel body and control-character checks; the first call showed only the limit's constant.
