```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each critical behaviour, name the test that pins it and report test-economy findings.

**Critical behaviours and the tests that pin them**
- A held row's account number maps to the hub letters that map to it now, whatever letter the row recorded. This covers a list remap, a number with several letters, a number with no letter, and the no-list registry path. Pinned by `TestClaude_HeldAccount_NamesTheHubLettersOfItsNumberNow` (`internal/shuttleengine/claudeengine/accountkeeper_test.go:23`).
- The cell format `A [1]` / `[3]` / `not read`. Pinned by `TestListedAccount_Text` (`internal/boardengine/listedaccount_test.go`).
- The README and `board-data.js` show the listed account, and never an entry's own account field or setting. Pinned by `TestRenderToDisk_ShowsTheAccounts` (`internal/boardengine/beammodes_test.go:26`).
- The `list --text` cells take only tasks with a row, use the hub letter now, and leave out idle tasks, notes and the root. Pinned by `TestListedAccountCells` (`internal/boardcli/accountlisting_integration_test.go:81`).
- `readEntryAccounts` filters to open tasks only (`internal/hubgeom/beammodes.go`): none. The `hubgeom` BeamModes integration tests assert only an empty `Accounts` map (`internal/hubgeom/beammodes_integration_test.go:146,273`). This is display only, not critical, so it is no finding.
- `HeldAccount` errors when `claude.yaml` or the registry fails to read, which shows as `not read`: none. This is a display failure path, not critical, so it is no finding.

**Findings**

1. LOW, class `consistency`, `internal/boardcli/accountlisting_integration_test.go`. The tier-1 test `TestListedAccountCells` repeats corner rows that cheap tier-0 tests already hold:
   - Its `"unlettered"` row (`account [9]`) repeats `NoHubLetterMapsToTheNumber` in `TestClaude_HeldAccount_NamesTheHubLettersOfItsNumberNow` and `NoHubLetterShowsTheNumberAlone` in `TestListedAccount_Text`.
   - Its `"remapped"` row (letter C on 2 becomes `B [2]` under `[A, B, C]`) repeats `TheHubListGivesTheNumberAnotherLetterThanTheRowRecorded`.

   The expensive test should drive the broad flow, which is one task with a row, one idle task and one note. The corner rows belong at tier 0 only.
   Evidence: `accountlisting_integration_test.go`, rows 107–109 and want 133–135 in the diff piece; `accountkeeper_test.go`, rows 74–78 in the diff piece.

No new test duplicates a whole existing test. `TestClaude_HeldAccount_NamesTheHubLettersOfItsNumberNow` covers a behaviour that no prior test covered: `TestClaude_PickAccount` pins picks, not reads. No assertion the diff removes is a loosened check: the dropped rows, such as the beam stop, `(inherited)` and `auto → B`, are behaviours the entry removes, and their inversions are asserted as absent.

Tool calls:
1. Grepped the `claudeengine` tests for existing `HeldAccount` tests and the `hubgeom` tests for BeamModes account tests. My context did not show whether a covering test already existed.
2. Grepped `beammodes_integration_test.go` for its account assertions and listed the `claudeengine` test names. I needed them to judge the coverage of the `readEntryAccounts` filter and whether the new test could be a row in an existing one.

I created no throwaway repositories.
