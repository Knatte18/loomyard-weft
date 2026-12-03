```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning each finding's search to check the fix covers every member.

Unchecked findings: none.

no findings

- **F1 (claims that the Agent deny is toggleable):** the search over `internal`, `docs`, `pattern`, `contracts` and `cmd` (excluding `docs/research`) showed no other such claim. `spec.go:96-99`, `docs/overview.md:753` and `claudeengine/config.go:61-65` agree that the Agent deny has no switch.
- **F2 (old test names and deny-command tests of the same shape):** apart from the excluded review and scratch paths, the only hits for either old name were in two point-in-time survey data files under `docs/research/speed/`, which need no update. The one `runHookCommand` call my search found on a rendered deny of this shape is the merged test at `hookcmd_integration_test.go:505`.
- **F3 (areas the blast radius must cover):** the files changed since the merge base include both the Claude engine and `internal/battencli`, which `hub` is meant to cover as one word.

Tool calls:
1. `grep` for Agent-deny toggle or switch wording: my context only had a search for "toggleable" and `deny_agent_tool`.
2. `grep` for the old test names and for `runHookCommand` calls on rendered denies: my context's name search predates the edit and did not search for sibling tests of this shape.
3. `git diff --stat` from the merge base: my context had only the stat of the fixer's own commits.

I created no throwaway repositories and changed no files.
