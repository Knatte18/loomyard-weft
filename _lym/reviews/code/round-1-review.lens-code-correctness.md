```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the functions and branches this diff changes in `internal/orchcli`.

**Functions and branches, the case I ran for each, and the result**

- **`applyOrchRules`, legacy entry present, new entry absent, text `"new"`** (legacy order 7): `legacyExists` is true and `Remove(legacy)` succeeds. The text is not blank and `exists` is false, so the order is 7 and `Set` creates `repo-orch-rules` with order 7 aimed only at `orch-prompt`. Correct.
- **Legacy present, new entry absent, blank text**: the legacy entry is removed, `!exists` returns nil, and the store ends with neither entry. `writeOrchRules` reports `cleared: true`. Correct.
- **Both entries present, text `"new"`** (a hub where someone set the new slug by hand): the legacy entry is removed and the new entry is patched without `Order`, so it keeps its own order. No duplicate is left. Correct.
- **Both entries present, blank text**: both are removed. Correct.
- **Neither entry present, blank text**: returns nil. This is the existing behaviour. Correct.
- **Neither entry present, text set**: the order is `orchRulesOrder`. Correct.
- **`Remove(legacy)` fails**: `Remove` errors only on a missing slug, and it is called only after `Get` found the entry, so this cannot fail. Correct.
- **`Set` fails after the legacy entry was removed**: `applyChange` (`internal/heddlecli/verbs.go:716-719`) skips `file.save` when the change returns an error. The in-memory removal is never written, so `heddle.json` keeps the legacy entry. Correct, with no inconsistent state.
- **Legacy entry that carries a `when` condition** (`lym heddle set orch-rules --when-tracks ...`): the new entry is built from a patch with nil `Tracks` and takes only `legacy.Order`. The condition is dropped silently, so rules that rendered only in some repositories now render everywhere. Takeover of an existing `repo-orch-rules` entry keeps its `When`, because the existing entry is the candidate. Minor inconsistency; see finding 1.
- **`rulesCmd` Long `fmt.Sprintf`**: the text has five verbs (`%s %s %s %s %d`) and the call passes five arguments of matching types. Correct.
- **`writeOrchRules` envelope**: the `slug` field is `orchRulesSlug` (`repo-orch-rules`) on every path, including a legacy takeover. Correct.

**Findings**

1. **LOW**, class `design`, at `internal/orchcli/rules.go:125-131`.
   A legacy `orch-rules` entry taken over by `applyOrchRules` passes on its order but not its `when` condition. A hub whose legacy entry carried `--when-tracks` silently loses that condition on the first write.
   Evidence: `rules.go:113` reads `legacy`, and `rules.go:128-130` copies only `legacy.Order`. `heddleengine/store.go:286-293` sets `When` only from `p.Tracks`, and a new candidate starts with no `When`.
   Fix: carry `legacy.When.Tracks` into `patch.Tracks` when present, or say in the help text that the condition is not carried over.

No other correctness defects found.

**Tool calls**

- `internal/heddlecli/cli.go` `ChangeStore`: to check whether a failed change is saved; the manifest lacked the save path.
- `internal/heddlecli/verbs.go` `saveLocked` and `heddleengine.Save`: same reason, to follow the save after the change.
- `internal/heddlecli/verbs.go` `applyChange`: to confirm that a change error skips the save.

I created no throwaway repositories.
