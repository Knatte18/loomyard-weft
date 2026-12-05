```yaml
lens: fix-affected-set
outcome: reported
```

No findings. Both stencils and the summary carry the new wording at every site I found, and the allowlist entries now match main.

- **F1 and F3 (stencil wording):** a grep for the old "only when an edit needs it" and "files your change touches" wording finds nothing in the stencils or `internal/heddleengine`. The only "files the change touches" hits are unrelated `internal/gatecli` comments and `docs/overview.md:1082`, all about the failure report. No other stencil (`loom-block-plan-cards.md:76` only defines `Uses:`) still tells the implementer to read every target and `Uses:` file.
- **F2 (allowlist):** `git diff main HEAD` on `internal/fslink/linkcalls_enforcement_test.go` and `internal/lymcwd/enforcement_test.go` shows no `account-dir-trials` difference. The `lymcwd` entry sits at line 127 on both main and the branch, so the merge conflict is gone.

No throwaway repositories created.

Tool calls (3):
1. `grep` for the old F1 and F3 wording across `*.md`, `*.go`, `*.json` and `*.yaml` in the worktree. My context held only the three files the fixer edited, not the rest of the repository.
2. `git diff main HEAD` plus `grep` on the two allowlist test files. My context held only the fslink file, and not main's or the `lymcwd` side.
3. `grep` for other stencil or heddleengine lines that tell an implementer to read `Uses:` entries. The repository-wide stencil set was not in my context.
