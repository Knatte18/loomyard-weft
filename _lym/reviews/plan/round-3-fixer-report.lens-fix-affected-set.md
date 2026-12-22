```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix for F17, the only finding, covers every member of the sets it rests on.

**Unchecked findings:** none.

**MEDIUM** — `_lym/plan/27-fabriccli-second-cut.md`, **Edit:** list and the search bullet: the places a deletion reaches leave out a guard that lists a `fabriccli` test file by path.
- `cmd/lym/cwdmutation_test.go` names `internal/fabriccli/cli_test.go` in `cwdMutationSubjectFiles` and in its `//lym:watch` line.
- `scankit.RequireFloor(t, scanned, len(cwdMutationSubjectFiles), ...)` fails `TestCwdMutation_MigratedFilesStayChdirFree` once that file is gone.
- `TestCommand_CloneFlow`, one of the card's named candidates, lives in `cli_test.go`, so the card can empty that file.
- The card's Edit list has no `cmd/lym` entry, and its `grep -rnw` searches test and stand-in names only, so it never hits a file path.

**LOW** — the search bullet in cards 25 to 28: it searches "each deleted test's and stand-in's name" (card 28: "helper's"), not the name of a deleted or emptied test file.
- The inventory sections that cards 25 to 27 name have a "Test files" column, for example `fakeSubstrates | teardown_test.go, cancel_test.go, originseams_test.go, sessiondown_test.go`.
- A row whose stand-in stays would keep naming a file the card deleted.

Otherwise the sets are covered. Every test name cited outside the test files and dated reports is in a file that some card among 25 to 28 lists (`followup.go` and the five `pattern/` entries). The other `pattern/` citations of these packages' test files are either listed by a card or point at guard and scan tests the cards keep.

Tool calls (none created a throwaway repository; the calls wrote temporary name lists under `.scratch/` and removed them):
1. Test names across the tree outside test files and dated reports: the parent's search did not cover `tools/`, the rest of `docs/` or the repository root.
2. Test file paths cited elsewhere: the context had searched names only.
3. Bare test file names in `pattern/`, `cmd/`, `tools/` and the inventory, plus where `TestSandboxedRoleGuard` lives: neither was in context.
4. `cmd/lym/cwdmutation_test.go` and `pattern/PATTERN-tent-exits.md:74-76`: neither had been read.
