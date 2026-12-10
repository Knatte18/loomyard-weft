```yaml
lens: fix-code-correctness
outcome: reported
```

fix-code-correctness lens, on the F1 change set (commit 43a0c2de7): two doc comments, with no code, signature or test changed.

no findings

The F1 change touches only `internal/gitexec/doc.go` (package doc, `# Repository config`) and `pattern/PATTERN-gitrepo-client-boundary.md`. It has no function, branch or caller to step through, and it adds no test.

I checked the new text against the code:
- **The warning claim holds.** "Its install logs a warning, and the add or clone goes on" matches `internal/fabricengine/runners.go:307-311`. When the install fails, `runHookInstall` logs `logger.Warn` and returns a nil error.
- **The add-or-clone claim holds.** The hook install action comes only from the add flow (`internal/fabriccore/add.go:359`) and the clone flow (`internal/fabriccore/cloneflow.go:393`).
- **"Neither installed nor run" holds.** It matches what the review established: `hostInputs` lists `p.stateDir` as a host input that no write grant may reach, and nothing grants `git-hooks`.

The gate passed and the comment linter returned ok after the rewrap.

Throwaway repositories created: none.

Tool calls:
- grep for `HookInstall` in `internal`: my context did not show which flows emit the hook install action, which I needed to confirm the "add or clone" wording.
