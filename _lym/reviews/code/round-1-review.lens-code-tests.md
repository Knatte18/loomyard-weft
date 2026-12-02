```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Per critical behaviour, the test that pins it:**
1. A task's account lookup order (pin, then the entry's `account`, then the nearest `task_account`, then `account`): `TestLookupAccount` rows "a pin wins…", "a beam's task_account decides…", "a nearer place setting only account…", "a task_account of \"\" leaves…" (`internal/dobbyengine/tasksetting_test.go:282-315`). Covered.
2. An orch never takes `task_account`: `TestLookupAccount` rows "a beam's orch runs on its own account…" and "a beam's orch that sets no account takes the account above…" (`tasksetting_test.go:318-333`). Covered.
3. `LookupWithSource` sends both account keys through the same walk: the new assertion in `TestLookupAccount`'s loop (`tasksetting_test.go:374-384`). Covered.
4. The pin is written by `set <letter>` and cleared by `set auto`/`default`: `TestClaude_SetAccount` rows "ALetterPinsTheWorktree…", "ALegacyNumberPins…", "TheLegacyDefaultClearsThePin…", "AutoClearsThePin…" (`accountverbs_test.go:144-167`). Covered.
5. At launch a pin wins, an unpinned row follows the setting, and the prime is never pinned: `TestPrepare_SettlesTheRowAtLaunch` rows at `accountrow_test.go:155-167`. Covered against the engine's stub `toldAccountSetting`.
6. hubgeom passes the pin into the chain at launch (`worktreeAccount` sets `chain.Pin` only for a task): **none**. `TestEngineWorktree` calls `Account("")` only (`engineworktree_integration_test.go:92`), and no hubgeom test passes a non-empty pin.
7. A pinned row resolves in the listing's cell and wins over the entry: `TestListedAccountCells`, "own" row (`accountlisting_integration_test.go:158,169`). Covered.
8. Cell text `auto → B`, a letter shown whatever the row, and no `(inherited)` on an unresolved cell: `TestListedAccount_Text` (`listedaccount_test.go:303-311`). Covered.
9. README and `board-data.js` carry the resolved account, and the Settings table has the Tasks' account column: `TestRenderToDisk_ShowsTheAccounts` (`beammodes_test.go:101-123`). Covered.
10. `task_account` is refused in a plain project's `run_settings`: `TestNewTask_PlainProjectRunSettings` row "TheTasksAccountIsRefused" (`task_test.go:452`). Covered. The refusal in a run profile or a task's `run_settings` (`RefuseAccountSetting`) has no test, but a missing test for a refusal is no finding.

**Narrow tests a broad test could hold:** none. The new rows sit in existing table tests, and the `TestLookupAccount` loop's added `LookupWithSource` assertion merges what would otherwise be a separate test.

**Loosened checks:** none. Rows in existing tests changed from unpinned to `Pinned: true` (`accountenv_test.go:10`, `command_test.go:349`, `accountrow_test.go:217`), but each keeps its stated behaviour under the new pin semantics. The removed row "FixedEntryChangedAfterItsRowWasWritten" pinned the `runs on <n>` behaviour that the decision record replaces, and "LetterShowsTheLetterWhateverItsRow" takes its place.

**Findings:**
- **MEDIUM**, class `design`, at `internal/hubgeom/engineworktree.go:58-60`: no test would fail if `worktreeAccount` stopped passing a task's pin into the chain, or passed it for a beam or the prime.
  - The engine tests stand in a stub that honours the pin itself (`accountrow_test.go:184-190`), and `TestEngineWorktree` passes only `""` (`engineworktree_integration_test.go:92`).
  - If the wiring broke, `decideRow` would still mark the row `Pinned` (`accountrow.go:140`) while writing the chain's value as its `Value`. That silently rewrites the operator's pin to another letter, which corrupts the record.
  - Fix: add a pinned case to `TestEngineWorktree`'s table. A task row calls `Account("B")` and expects `B` with the pin's place; a beam or prime row calls `Account("B")` and expects its own `beam.account`.

Tool calls: one grep of the hubgeom and battencli tests for an `Account(...)` call with a non-empty pin, and of `accountverbs_test.go`'s held rows. My context lacked the hubgeom test bodies beyond the diff hunk. I created no throwaway repository.
