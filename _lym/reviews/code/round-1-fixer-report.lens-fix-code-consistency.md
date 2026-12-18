```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix change set (F1–F3, F5, F7–F10).

Sets left unchecked: none.

No findings.

Shell note: my first call began with `cd` to the worktree root, against the no-`cd` rule. The parent's shell had been left in `internal/burlerengine`, so check where it now sits before using relative paths. I created no throwaway repository.

Tool calls, each a search my context lacked:
- grep for other restatements of the dispositions wording across `contracts`, `plugins` and `internal` (F1).
- grep for other copies of the save rule, and every consumer of `fan-fragment-run` and `fan_member` (F3).
- grep for the working-directory sentence and its fragment's includers (F5; the output was truncated to a preview).
- grep for `Pattern-Departure` across the stencils (F7, F10).
- narrower rerun of the F5 search, with a look for the trailer section in `loom-plan-spec.md`.
