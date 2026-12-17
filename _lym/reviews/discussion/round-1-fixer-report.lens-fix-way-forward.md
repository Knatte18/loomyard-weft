```yaml
lens: fix-way-forward
outcome: reported
```

Task: fix-way-forward check of round 1's changes to the decision record and the support log.

Ways forward checked:
- **D2 copy helper and its criterion "only the copy helper calls `hubforge.Copy*`":** can be carried out. Every copy call site is in package `loomcli`, where `waitForFixtureProcessesToExit` lives. The builder cap refuses only a rise, and the helper lowers the count.
- **D2 select-based wait:** can be carried out in the cleanup loop, and the existing linux test still drives that cleanup.
- **D1 order, E after D:** leads on. D lowers its two ratchet entries, then E lowers `decision.go`'s, and G follows.
- **D7 wording, D9 wiring members, D11's goto-guard point:** each is reachable. `arm`, `wire`, `verifySource`, `wireTreeScope` and `startPusher` all exist and are called by the verbs' own code.
- **D6 moves under the rewritten Files line:** not fully possible, see the finding.

Finding:

1. **MEDIUM. D6, the rewritten Files line.**
   - **Summary:** E is told to move `recordhistory_test.go`'s rows with the trailer reading, but the list leaves out files that move forces E to edit. D1 says a task "changes only the files D3 to D7 name for it", so E cannot both finish the move and keep to its list.
   - **Evidence, dropped by this fix:** the rows build their input with `recordReplacedValue` (`recordhistory_test.go:32`). Rows in `internal/loomcore` cannot call that unexported `loomcli` function, so the function either moves too or is duplicated. If it moves, `decisionreplace_test.go:469` calls it and must change, and this fix removed that file from D6.
   - **Evidence, missing before the fix as well:** `driftwiring.go:374` calls `parseRecordReplaced`, part of the trailer reading. `ruling.go` uses the `decisionWay*` constants of `decision.go`, such as `decisionWayLock` at `:122` and `decisionWayNoRecord` at `:160`. `decision_test.go:1317` uses `decisionWayNoticeTooLong`.
   - **Change that resolves it:** add to D6's Files "and the files that call a moved function or constant, for that call alone". None of the files above is in another task's Files, so the parallel order still holds.

Calls made:
- One Bash call read five things my context lacked: the test files' package clauses and build tags, the body of `RequireFixtureBuilderCap`, the `decisionWay*` uses by line, `decisionreplace_test.go:455-480` and `driftwiring.go:365-382`.

No throwaway repository was created.
