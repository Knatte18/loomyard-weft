```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning each set finding's search to check the fix covers every member.

**Findings left unchecked:** none. F4 changed no code, so there was no set to cover for it.

**Result:** no findings.

- **F9:** the other settle-record readers can't mistake an `opened` record for anything that settles. `holdreading.go` looks only for a trailing hand-over, `RestepRecorded` is the restep reader, and `attemptClosed` and `repairCount` filter by action.
- **F2:** the only blocked-status persist that appends no entry is the restore path. The `StateBlocked` literals in `loomcli` only build halt notes.
- **F5 and F15:** every caller of `RowStopNotice` and `HandBackNotice` passes the new arguments. The code and docs search turned up no other text with the old key shape or marker.
- **F6, F7, F11:** the new tests cover every branch and failure path the findings list.
- **F14:** the packages the blast radius names match the branch's `diff --stat`.

Outside this lens: no test pins that loom wires `PreconditionHaltsLeaveNoEntry: true` and batten leaves it false.

Tool calls (6), each for something my context lacked:
1. grep of settle-record readers: the context held only some of them.
2. `git diff --stat` with an `:!_lym` pathspec: needed the branch's changed files for F14; it failed.
3. grep for halt key and marker mentions in code and docs: not yet searched across them.
4. grep for driver wirings and blocked-state writers: needed the F2 and F5 sets.
5. Read the context around the other settle readers and the `loomcli` blocked-state literals: not previously shown.
6. `git diff --stat main...HEAD`: the retry of call 2.
