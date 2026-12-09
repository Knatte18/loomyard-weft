```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

- Glob match on tracked files (`:(top)` pathspec, so a nested `*.ipynb` matches) and the render narrowing that follows: pinned by `TestHeddleCLI/OperatorEntryRendersOnlyWhereTheRepositoryTracksItsGlob`, which commits `notes/analysis.ipynb` and checks the entry appears only after that commit (`internal/heddlecli/cli_integration_test.go` diff lines 131–139).
- An anchor in no repository, or an empty anchor, tracks nothing: pinned by `TestApplicable` through `trackQueryAt("")`, and by the `fileTargetWant` expectations at a temporary anchor.
- A condition git cannot answer leaves its entry out with a warning, never rendering it silently: pinned by `TestApplicable` (`condition_test.go` lines 190–196).
- The shipped `lym-notebooks` entry stays out of a hub with no notebook: pinned by `TestRender`, which asserts `## Edit a Jupyter notebook` is absent (`render_test.go` diff line 731).
- Operator entries render after shipped and before repository, under their own heading, in both the file and the passages: pinned by `TestRender/OperatorEntriesRenderBetweenTheShippedAndTheRepositorysUnderTheirHeading` and by the CLI test's suffix check.
- A malformed operator file does not stop a render and gives one warning: pinned by the same `TestRender` subtest (`render_test.go` diff lines 767–779).
- Unknown condition keys survive a load, edit, save and reload (tolerant records, data loss): pinned by `TestStore/UnknownKeysSurviveEdits`, via the new `since` key in `storeWithUnknownKeys` (`store_test.go` diff lines 245 and 253).
- Setting and clearing a condition through `Patch.Tracks` keeps the other fields: pinned by the `TestStore` partial-Set rows (`store_test.go` diff lines 277–288).
- An operator write saves the operator file, never the repository store, and starts no sync: pinned by the CLI test (`rec.saves`/`rec.syncs` check, cli_integration_test.go diff lines 118–123).
- `list` shows operator entries with layer `operator` and their condition: pinned by the CLI test.
- Bolt replayer merge of the new `when` field (record corruption across machines): **no test**.
- The operator-file lock guarding against a lost update from concurrent `set --layer operator` writes: **no test**.
- The anchor threaded through `StandingPassages` into the reader: not critical (a break drops conditioned prompt passages and corrupts no record), so no test is required.

**Findings**

1. MEDIUM, design, `internal/heddleengine/replayer.go:42` (the new `when` field row): no test pins the replay of `when`. `TestReplayer` covers text, order, unknown keys, added and removed entries, but has no case where a commit changes only an entry's condition, or where both sides change it. A broken `Get`/`Set` row, such as one that compares pointers rather than `conditionText`, would silently drop or overwrite a condition on replay. That corrupts `heddle.json` across machines and widens an entry to every hub. Evidence: `internal/heddleengine/replayer_test.go` subtests (listing above; no `when`/`When` match in the file). Fix: add a `when` row or assertion to an existing `TestReplayer` subtest, such as `TextOnlyTheCommitChangedIsApplied`, rather than a new test.

2. LOW, design, `internal/heddlecli/verbs.go` `saveOutsideBolt`: the operator-file lock that serializes concurrent operator writes has no test. Two concurrent `set --layer operator` calls could each load, change and save, and the second would erase the first's entry (data loss). The Bolt path has a lock-contention case (`cli_integration_test.go:873`, `BoltLockWait`); the operator path has none. Evidence: verbs.go diff lines 697–710; the CLI test has no contention case for `OperatorLockPath`.

3. LOW, consistency, `internal/heddlecli/cli_integration_test.go`, the new subtest's first `requireRefusal(... "--when-tracks", "[x") ... "does not parse"`: this duplicates `TestStore`'s row `ConditionGlobDoesNotParse` (`store_test.go` diff line 263), which already pins the same refusal at the store. The CLI only forwards the flag into `Patch.Tracks`, and the subtest's successful `--when-tracks '*.ipynb'` set already proves that forwarding. Fix: drop the CLI refusal line.

Tool calls:
1. grep of `replayer*_test.go` for `when` and the `TestStore` round-trip span: the context lacked the replayer tests and the save/reload part of `UnknownKeysSurviveEdits`.
2. The `TestReplayer` subtest list: needed to confirm no subtest covers per-field `when` merging.

No throwaway repositories were created.
