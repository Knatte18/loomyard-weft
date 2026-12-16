```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's whole set.

Findings whose set I left unchecked: none for F1, F2, F4, F5 and F6. I ran no search for F3 (a single test table, already in context) or F7 (a single line).

1. **LOW**: `_lym/landing/summary.md`, `## Tests`. The list omits the row this fix added, `TestClearWorktreeSandbox/RootAtASubfolderAnchorIsCleared`. The section lists the change's other new and changed test rows, one bullet each.

2. **LOW**: F2's twin sites, which the fix did not touch. F2 now names the anchor in teardown's way forward, but other refusals for the same verb still say to run `lym harden sandbox clear` "in the task worktree":
   - `internal/landingshed/finalize.go:349`
   - `internal/shedadapters/bouncer.go:1712`
   - `internal/hardenshed/reap.go:148`
   - `internal/hardenshed/round.go:23`

   In a subfolder-anchored hub, a reader who runs it at the worktree root is refused by the strict cwd gate. The wording is vague rather than wrong, and it predates this change, so it may fall outside the fix-check scope.

No other sibling disagrees:
- The sandbox root callers (`hardencli/cli.go:137`, `loomcli/hardenwiring.go:220`) pass the anchor, and no remaining doc derives the root from the worktree root.
- The Go comments that mention `PATTERN.md` all put the anchor first and the root second.
- All six directive stencils now carry the root fallback.
- `teardown_test.go:630` expects `/hub/slug`, which is still correct for a root anchor.

Tool calls (each searched repository text my context did not hold):
1. grep for `harden sandbox clear`: the F2 sibling sites.
2. grep for `PATTERN.md` next to "root": the F1, F4 and F5 doc siblings.
3. grep for `SandboxRoot` and sandbox root location wording: the F6 set.
4. grep for `PATTERN.md` and `pattern/` in the non-directive stencils: the other F1 pointers.
