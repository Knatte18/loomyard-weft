```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set (F2–F5).

**LOW: `_lym/landing/summary.md` "What changes", the `lint-comments` bullet (line 18), left stale by the F4 fix**
- **Problem:** the change description says "`lint-comments` help says where it runs from; its clean answer already names the worktree it linted." It omits that the findings answer now names the worktree too, and that the help says so.
- **Evidence:** `internal/loomcli/lintcomments.go` now adds `"worktree": c.env.WorktreeRoot` to the findings `ErrFields`, and its `Long` text says "a clean answer and a findings answer name in their \"worktree\" field". This new output field is a behaviour change the description does not list. The fixer may edit this file under its change description rule, which also requires `lym loom validate-description` afterwards.

I found no other disagreement:
- The `resolvePersistentPreRun` doc comment still holds with the new resolver choice.
- `arm` and the pre-run now pick the resolver the same way.
- The F4 help text and the test header comment match the code.

Tool calls:
- `grep` over `doc.go`, `fmtverb.go`, `wiring.go`, `cli.go`, `summary.md` and `lymcwd.md`, looking for twin descriptions my context did not show.
- `Read` of `_lym/landing/summary.md`, which my context did not hold.

No throwaway repositories created.
