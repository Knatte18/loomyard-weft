```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1–F4 change set agrees with its surrounding text and twins.

**LOW: pair-call hold is said to be renamed by "a later walk", which nothing guarantees**
- **Changed text:** the `reconcileWorktree` doc comment in `internal/hubreconcile/walk.go` ("every number while listCommitted is false ... Such a number stays, and the worktree is reported skipped so a later walk renames it"). Also its neighbour in `internal/hubreconcile/doc.go` (the new line "The pair call runs no hub-wide write, so it renames no number.", under a paragraph where a held rename "waits and leaves the stamp stale").
- **Summary:** on a pair call the skipped report is thrown away and the stamp is not touched. With a current stamp, no walk runs until the next build, so a number in that pair's `beam.yaml` stays until then.
- **Evidence:** `reconcilePair` does `_, _, err := reconcileWorktree(geom.BoardDir, w, revision, false, hooks)`. `ensure` returns `reconcilePair(...)` directly and never writes or clears the stamp. `doc.go` "The pair call" says "reads and writes no stamp". The pair call has a production caller, `reconcileTaskPair` (`internal/battencli/wire.go`). The legacy value still loads, so only the wording is wrong. One sentence saying a number held by a pair call waits for the next full walk, which a current stamp defers to the next build, would settle it. The `_lym/landing/summary.md` "Held renames" bullet ("a pair call renames none either ... a later walk retries") reads the same way, although its retry clause is limited to "a walk that holds one".

No other findings. These agree with the change:
- The `PATTERN-config-layers` sentence.
- The `dobbyengine` package doc, including the reordered bullets, and the `RenameWorktreeValues` doc.
- The updated test header comment.
- The `walkHub` and `carryMovedRunSettings` comments.
- The "Blast radius" line, which passed `validate-description`.

Tool calls:
1. `grep` for pair-call callers and other statements of the held-rename rule, because my context did not show the callers of `Options.Pair`.
2. `sed -n` on `internal/battencli/wire.go:335-358`, because my context did not show that caller.

I created no throwaway repositories.
