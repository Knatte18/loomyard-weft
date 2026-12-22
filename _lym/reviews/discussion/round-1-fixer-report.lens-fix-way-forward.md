```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that the steps, rows, tests and ways forward this fix introduced can be carried out and lead to progress.

**LOW: D12, "read after a whole-package `lym gate test --no-carry --tier 1` run in the part's own worktree. The before run comes ahead of the part's first edit."**
- Summary: the command names no package, so the new before run, taken as written on an unedited tree, measures nothing.
- Evidence: `lym gate test --help` says that with no targets and no `--gate`, the scope is "the diff from the parent merge base". Before the first edit that diff is empty, so no row appears whose `measured` time matches the run, and the condition D12 sets cannot be met. "Whole-package" hints at a target, but the quoted command leaves it out. The `--tier 2` sentence for T1 and T2 does say "of the package".
- What closes it: write the package path into the command, such as `lym gate test ./internal/<package> --no-carry --tier 1`.

These steps hold, judged from what the context already shows:
- **D3 step 4:** both ways out, a pair no later step lands or a reset of the task branch, can be done in the shared hub.
- **D5 `CheckoutRefusesUnreachableOrigin`:** the push flow already adds a pair it can run on, and the step restores the origin URL.
- **D7 reach claims:** the parent's coverage runs show the D4-kept `internal/pairteardown` tests reaching `CodeTipReadKept` and `TakeoverSlugs`. The `--parent` add calls `RefuseAddParent`.
- **D10 and D11 ratchet entry:** the guard's own failure text asks for the lowered entry, and D11 now allows that edit.
- **D11 rows for T1, T2, L1 and L3:** each named test and row exists, and the waits put each part after the one it depends on.
- **D12 time match:** `measured` and the `start` in `tier_runs` both come from the record's start.

Further tool calls: none. Throwaway repositories: none created.
