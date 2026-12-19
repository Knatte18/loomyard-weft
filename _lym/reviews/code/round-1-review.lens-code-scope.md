```yaml
lens: code-scope
outcome: reported
```

**code-scope lens:** tracing each change in the diff to the decisions D1–D9 and the three "Added after Discussion" entries.

**Per change → decision**

| Change | Traces to |
|---|---|
| `judgeHoldWrite`, sync rules and their tables | D1–D3 (cards 1–2) |
| `judgeRunSettingsCaller`, intake rules and their tables | D1–D3 (cards 9–10) |
| creelengine tenting, delivery and mail rules (`mailrules.go`) | D1–D3 (cards 13–15) |
| slackengine `loopWait`, mention and prune tables; retry and relay rules | D3 (cards 20–22) |
| boardengine rig and four flows, `SetHoldSetterBeforePush`, `boardtest` sync removal and `doc.go` | D4, D5 (cards 3–6) |
| `TestUpsertVerbs`, `TestPromoteVerbs`, `TestPruneVerbs` | D5 (card 7) |
| `TestIntakeFlow` | D5 (card 11) |
| creelengine rig, creelcli shared hub | D4, D5 (cards 16, 18) |
| slackengine `rig_test.go` | D4 (card 23) |
| Deletions per package | D6 and the deletion-by-report addition (cards 8, 12, 17, 19, 24) |
| Three builder-cap tests | D7 |
| Commit-message figures and rule map | D8 |
| `PATTERN-tent-exits.md` holder line | D9 |
| `filelength_test.go` ratchet | Forced by card 15 |
| `testonlycode` allowlist entry | Forced by card 1 |
| Added `RemoveTask`/`SetDeps` assertions | Forced by the card 8 deletions |

No change is unrequested scope.

**Per decision → changes**
- **D1–D3:** the rule moves and tables above.
- **D4:** built for boardengine (partly, finding 2), creelengine, creelcli and slackengine (finding 3). Nothing for boardcli (finding 1).
- **D5:** the flows above.
- **D6:** the deletions.
- **D7:** the three caps.
- **D8:** the commit text.
- **D9:** the repointed line.
- **Deletion by report:** the cut commits.
- **Redundancy run tags:** a process rule, so nothing in the diff is expected.
- **`TestTriageStart` keeps six refusals:** satisfied by leaving it unchanged.

**Findings**

1. **MEDIUM, scope: boardcli has no shared rig** (`internal/boardcli/intake_test.go:238`, `internal/boardcli/intakestrand_test.go:24-59`).
   - D4 and the Goal ask for one rig file per package, in its external test package. The diff adds none for boardcli.
   - The per-file builders (`newIntakeBoard`, `newTestShuttle`, `newIntakeStrand`, `newStrandBoard`) stay where they were.
   - `TestIntakeFlow` is in internal `package boardcli`, while `TestCLI` is in `boardcli_test`.
   - The plan has no boardcli rig card, and card 11 places the flow in `package boardcli`. The gap is between the record and the plan, and the diff follows the plan.

2. **MEDIUM, scope: boardengine per-concept board builders remain** (`internal/boardengine/expect_test.go:18`, `park_test.go:19`, `project_test.go:22`, `rename_test.go:26`, `motifreason_test.go:21`).
   - D4 says the per-concept `newXBoard` helpers go. Card 8 step 3 names `newExpectingBoard` and `newParkBoard` among those to replace with one builder in `broadrig_test.go`. Both still exist.
   - Only the sketch, promotion, intake, queue and test-board builders were folded in.
   - Other external-package builders still construct their own board: `newProjectBoard`, `newRenameBoard` (`newTestBoard` plus a clock), `newMotifReasonBoard`, `newGuardedBoard` (`intakeguard_test.go:23`), `newRecordUpsertBoards` (`recordupsert_test.go:33`) and `newTriageBoard` (`triageguard_test.go:31`).

3. **LOW, scope: slackengine per-loop harnesses are still in their loop files** (`outbound_test.go:30`, `bridgein_test.go:73`, `bridgeout_test.go:54`, `keeper_test.go:33`, `relay_test.go:135` and `:1173`, `holder_test.go:101`).
   - D4 names them as replaced by one rig file, and card 23 lists them under Edit. The diff moved only the stand-ins and the base `harness`.
   - The builders already build over `harness` or the rig's stand-ins, so card 23's wording ("becomes a builder over the one harness") can be read as met.

**Tool calls**
1. Grep of board-builder definitions in boardengine and boardcli, test package names, and slackengine per-loop builders. The diff showed only changed hunks, not the builders left untouched.
2. `awk` over the boardengine builder bodies. Needed to see which of them construct their own board.
3. Grep for test helpers orphaned by the deletions (D6). Uses outside the changed hunks were not in context. It found no orphan among the names checked.
