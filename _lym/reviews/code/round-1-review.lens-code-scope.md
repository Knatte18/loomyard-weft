```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the review range `396fd1e3e..HEAD` to the decision record's goal points and its `Added after Discussion` entries.

**Changes in the range:** none. HEAD is `396fd1e3e54e147579d43c4c696edc3bf3f887e1`, the same commit as the base. `git log 396fd1e3e..HEAD` lists 0 commits and `git diff --stat` is empty (from the handler's Bash output). With no hunks, no change can be unrequested scope.

**Decisions and what builds each:**
- **Goal "Idea": find what the hub-wide `--set` cases race with and make them hold, or say why they cannot.** The two added entries amend this, and they win where they differ: say why, change no code. No diff change builds it, and none is needed. `_lym/landing/summary.md` carries the "say why" part, and it is outside the diff.
- **Added: "Close as overtaken by bbfccc5a6".** It asks for a stop summary and no code change. The empty diff meets the no-code part. The summary part is `_lym/landing/summary.md`, not a diff hunk. `bbfccc5a6` is an ancestor of HEAD, and its diff adds `isEventRecordCommit` at `internal/configcli/configcli_integration_test.go:861-865`, used at :274 and :385.
- **Added: "No bug fixed: overtaken by bbfccc5a6, no code or test change".** The empty diff meets it: no code or test change, and no test added.

**Findings:** none. No change lacks a decision, and every decision that asks for a diff change asks for none.

Tool calls: none. Throwaway repositories created: none.
