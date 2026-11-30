```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (lens `fix-code-correctness`).

**Findings**

1. **LOW.** Changed text: the two new `onJudge` rows in `TestGoDriver_Settle` (`internal/sheddriver/drive_test.go`), the unrecorded hand-over row (`permkit.Chmod(..., 0o444)`) and the unreadable settle records row (`permkit.Chmod(..., 0)`).
   - **Summary:** both rows depend on permission bits being enforced and have no root or Windows skip, so they fail where the bits are not enforced.
   - **Evidence:** run as euid 0, the 0o444 append succeeds. The hand-over then goes ahead, the calls gain `release` and `spawn:`, and the row fails. The mode-0 read also succeeds, so that row hands over instead of handing back. `internal/battencli/cleanup_test.go:308-315` and `:642-649` guard their `permkit.Chmod` rows with `runtime.GOOS == "windows"` and `os.Geteuid() == 0`.

**Traced with no defect**

- **`handOverOnNewerBoardCopy`:**
  - A `holdPause` error returns `(true, err)`, and both `tackle` and `arbitrate` propagate it.
  - An unreadable or running on-disk build, unreadable settle records and an already recorded hand-over each return `(false, nil)` after the hold, so the caller hands back.
  - A non-matching error or an unwired seam never holds.
- **Net non-test diff against `HEAD~3`:** it holds only the hold move and the comment edits. The deliberate breaks, including the removed `trackStop` and the `NewCall` read in `call.go`, are all restored.
- **New tests:** the parent's red run shows the pause row, the unrecorded row, the unreadable row and the amendment-target row each failing with its defect in place. Removing the hold altogether would also fail the pause row, because `hold` would be missing from the calls.

**Tool calls**

1. One Bash call: grep of `internal/battencli/cleanup_test.go` for the root and Windows guards, which my context lacked, plus the net non-test diff against `HEAD~3`, to confirm the final committed state after the broken intermediate commit.
