```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**List: each function or branch, the case run, and the result**

- `overviewPlaces`, the test store:
  - `house-rules` and `fenced-rules` give rows [0], `shared-rules` and the shipped agents-file entry give [0,1], settings entries give [3], `orch-notes` gives [7] and `prompt-notes` gives [5,6].
  - Sorted by `slices.Compare`, the order is [0] &lt; [0,1] &lt; [3] &lt; [5,6] &lt; [7]. A group whose rows begin another's comes first, and entry order inside each group follows `Ordered()`. Correct.
- `overviewPlaces`, an entry with no reaching row (an unknown target in a hand-edited store): `reachedTableRows` returns nil and the entry is skipped. Correct, and the same as before the diff.
- `overviewPlaces`, an entry aimed at `claude-file` plus `agents-file`: rows [0,1], same group as `agents-file` alone. Correct.
- `SortStableFunc`: no two groups share a row set, so the comparison is total and the order is deterministic. Correct.
- `reachedTableRows`, `agents-prompt` plus `orch-prompt`: rows [5,6,7]; the shared row 8 is excluded. Correct.
- `placeTitle`:
  - Mixed group `claude-file` plus `orch-prompt` (no rule refuses mixing deliveries) gives "`CLAUDE.local.md` and system prompt of every orch session". `ToUpper` on a leading backtick does nothing. Correct.
  - Prompts only, [5,6] gives "System prompt of every claude session and every codex session". Correct.
  - Empty targets cannot happen, because a group always has at least one row.
- `joinedList`: one item gives that item, two give "a and b", three give "a, b and c". An empty list is unreachable. Correct.
- `placeReach`:
  - [0,1] gives one "Rendered at every worktree's anchor." line, because the duplicate is dropped.
  - `board-policy-skill` plus `claude-file` gives two distinct lines.
  - A mixed file and prompt group gives the file line, then the prompt line, joined by "\n". Correct.
- `fileReach`: same branches as the old `placeReach` with the prompt case removed. Correct.
- `entrySummary(object bool, ...)`: true for the [3] group and false for text groups. Correct for groups of one kind.
- `object()` and `objectPlaceText` reading `targets[0]`: correct whenever a group holds only object targets or only text targets. `ValidateEntry` guarantees that on every write and replay path (`store.go:278`, `replayer.go:153`, `replayer.go:170`). See the finding below for the case it misses.
- `textPlaceText`: collapsed and open groups unchanged apart from the summary argument. Correct.

**Findings**

1. LOW, class `design`, `internal/heddleengine/overview.go:67-69` (`overviewPlace.object`) and `overview.go:325` (`objectPlaceText`).
   - **Summary:** a hand-edited store entry aimed at both `claude-file` and `claude-settings` forms the group [0,3]. `targets[0]` there is `claude-file`, so `object()` is false. The entry's JSON then shows as markdown text, under a reach line that ends "What heddle merges in, with the entry that sets each key:" with no object after it. Before the diff, that entry still appeared, folded, in the settings section.
   - **Can it happen:** `Load` does not call `ValidateEntry` (`shipped.go:164-180`; `ValidateEntry` is called only from `store.go:278`, `replayer.go:153/170` and `shipped.go:81/102`). `settings.go:73-74` names a hand-edited store as a real source of entries that were never validated.
   - **Effect:** only the overview's display, never a worktree file. That keeps it LOW.

No other wrong result, swallowed error or inconsistent state appears in the changed code. The changed functions make no fallible calls.

Tool calls:
1. Grep for validators and the `ReadLayers` definition: to find whether an entry can mix target kinds. My context lacked the validation sites.
2. Read `store.go:300-344`: the body of `ValidateEntry`, to see which mixes it refuses. Not in context.
3. Read `shipped.go:160-209`: the body of `ReadLayers`, to see whether loading validates. Not in context.
4. Grep for `ValidateEntry(` callers: to confirm `Load` does not validate. Not in context.

I created no throwaway repositories.
