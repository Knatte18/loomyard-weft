```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set.

Sets left unchecked: none.

**MEDIUM** — F1, `internal/fabriccli/roleguard.go` (the widened guard): the package doc in `internal/fabriccli/doc.go` still says only a merge task's darn writer may run the merge verbs.
- `doc.go:175-179` reads: "The sandboxed-role guard refuses these verbs from a task session outside a hub under its own sandbox root. / A merge task's darn writer may run these verbs in its own worktree: `merge-in`, `merge-stage`, `merge --continue` and `merge --abort`."
- The `# Sandboxed-role guard` section (`doc.go:184`) says a task session "runs only the reader verbs on the real hub" and lists no sampler exception.
- Both are now false for a sampler session. The review named only the three comments in `roleguard.go`.
- Size cap: the branch stands at 1,499 changed lines. Adding one line after `doc.go:179`, such as `// A sampler session may run the same four in its own worktree.`, makes it 1,500. Rewriting an existing line counts 2 and breaks the cap. The `## Size` figures in `summary.md` then need updating.

**LOW** — F1, `internal/fabriccli/roleguard_test.go:255`: the subtest is still named "a merge task's writer runs the merge verbs and no other mutating form", but its strand list now includes `ly:rewrite:sampler`. Renaming it changes a line that is not yet in the diff (2 changed lines), so the size cap applies here too.

I found nothing stale for the other findings' sets:
- the tree-sitter rule (F2)
- the `merge-in` and whole-tree gate wording (F3, F7)
- the `.lym/rewrite` list (F10)
- "anywhere in the hub" for `rewrite` (F11)

I created no throwaway repository.

Tool calls, each for text my context lacked:
1. Grep for role-guard and task-session mentions, to find docs outside `roleguard.go` (F1).
2. Grep for "tree-sitter" across the patterns, docs and the link test, to find other statements of the rule (F2).
3. Grep for "anywhere in the hub", "whole tree" and the rewrite plan path (F7, F10, F11).
4. `internal/fabriccli/doc.go`, `fabric.go` and `refusal-spec.md` around the guard text; only grep hits of them were in context.
5. The header of `roleguard_test.go`; I had not seen its first lines.
