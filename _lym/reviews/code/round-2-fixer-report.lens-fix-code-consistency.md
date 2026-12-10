```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change set agrees with its sibling docs and covers every place the hooks-directory statement appears.

Unchecked findings: none. I reran F1's search, the docs that describe lym's hooks directory and its post-checkout hook. It covered `internal/gitexec/doc.go`, `pattern/PATTERN-gitrepo-client-boundary.md`, `internal/lymdirs/doc.go`, `tools/sandbox/SANDBOX-FABRIC-SUITE.md` F16 and `_lym/landing/summary.md`.

**[LOW] `summary.md` still says the hook runs in every repository, which the new closed-area bound contradicts**

- **Changed text:** the new closed-area bound in `internal/gitexec/doc.go` ("Bound: a closed area grants no access to lym's hooks directory. Inside an area lym's post-checkout hook is therefore neither installed nor run.") and the matching line added to the PATTERN background.
- **Problem:** the change description's own statement of the same behaviour was left unchanged. `_lym/landing/summary.md` line 47 says "lym's hook now runs on every checkout lym makes, in any repository."
- **Why it matters:** inside a closed area that is false, and `summary.md` names no area bound anywhere. A reader of the change description misses the gap the F4 ruling accepted.
- **Evidence:** `_lym/landing/summary.md:47`. The hook install is emitted only by add (`internal/fabriccore/add.go:359`) and clone (`internal/fabriccore/cloneflow.go:393`), so the doc.go phrase "the add or clone goes on" holds.
- **Not stale:** `internal/lymdirs/doc.go:15` and SANDBOX F16 (line 529, which is not run inside an area) say nothing that contradicts the bound.

Further tool calls:
1. Grepped for the hook-install emitters and for the .md files naming the hooks directory, to check the "add or clone" wording and find twin docs outside my context.
2. Read SANDBOX F16, `internal/lymdirs/doc.go` and grep hits in `summary.md`, to compare their wording with the new bound.
3. Read `summary.md` lines 40–56 to quote the stale behaviour line in full.

I created no throwaway repositories.
