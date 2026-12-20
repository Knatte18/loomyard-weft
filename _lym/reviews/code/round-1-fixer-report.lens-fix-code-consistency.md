```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fixer's change set against its sibling callers, tests and docs.

Findings whose set I left unchecked: none. F3 is decision-class and I did not check it.

1. **MEDIUM**: `_lym/landing/summary.md`, "Design decisions" and "What changes". The change description now contradicts the code.
   - "`runTierChecked` skips a line equal to the result's `strayLine`" is false after the F9 change. It now returns whenever `result.strayLine` is set (`internal/gatecli/tierrun.go`, the `!listed || result.refusal != "" || result.strayLine != ""` guard).
   - "The result names at most `farmwire.MaxWrittenNamed` of them" omits `MaxWrittenNamedBytes`.
   - "A file whose content the worktree already holds is left untouched" now also depends on the executable bits.
   - The dropped-line bullet omits `.git` paths, non-regular targets, the deletion and non-regular count, and the unknown-writes line. It also omits the new `RunResult` fields `written_uncarried` and `written_unknown`.
   - "Only compile and vet checks of the changed packages ran here, and no test ran" is stale after the gate and red-check runs.
   - F5 and F6 are not yet applied in the text I hold (TestFarmListenerLifeCycle is missing and the door is still two-way). Skip that part if the edit is still pending.

No other disagreement found in what I searched: the callers of `writtenFiles`, the constructors and consumers of `RunResult`, the stray-line sites, and the copy-back wording in `docs/` and the package docs agree with the change.

Tool calls (3), none of which created a throwaway repository:
- A repo-wide grep for the copy-back wording and `MaxWrittenNamed`/`WrittenUnnamed`, because my context held only the files the fixer opened.
- A grep for `RunResult` constructors and consumers and for stray-line mentions, because sibling sites outside the edited files were not in context.
- `connection.go` excerpts plus a grep of `writtenFiles`/`StrayLine` callers and the lymnet package docs, because the farm-side relay and docs were not in context.
