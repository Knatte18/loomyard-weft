```yaml
lens: code-tests
outcome: reported
```

Task: map each behaviour the diff adds or changes to the test row that would fail if it broke, under the code-tests lens.

**Behaviour → pinning test**

1. A running run with a non-empty note gives `waiting <note>`. Pinned by `TestRenderChecklist` row "…parent lock on main held by other 1m" (`checklist_test.go:292`) and by `TestChecklistPoll_WaitLineKeepsTheNoteText/Running` (`checklist_test.go:1308`).
2. A running run with no note and no error gives `running <row>, waiting on no gate, lock, verify or agent`. Pinned by many `TestRenderChecklist` rows, for example `checklist_test.go:236`, `249` and `551`.
3. A running run whose hook fails gives `running <row>, wait unreadable: <err>`. Pinned by the `TestRenderChecklist` row "a running run whose wait read fails…" (`checklist_test.go:295-307`).
4. `checklistPoll` passes the hook's error through instead of dropping it. Pinned by `TestChecklistPoll_WaitLineKeepsTheNoteText/RunningHookFails` (`checklist_test.go:1309`).
5. `checklistPoll` runs no hook for a settled run. Pinned by `TestChecklistPoll_WaitLineKeepsTheNoteText/Done` (`checklist_test.go:1310`): the hook returns a note there, and the row expects `waiting on nothing`.
6. A paused run with a reason gives `paused, waiting on a resume: <reason>`. Pinned by the `TestRenderChecklist` row "a paused run's wait line names its pause reason" (`checklist_test.go:308-320`).
7. A paused run with no reason gives `paused, waiting on a resume`. Pinned by the `TestRenderChecklist` row at `checklist_test.go:1018-1030`.
8. A blocked run with an empty activity wait gives `blocked at <row>, waiting on a resume`. Pinned by the `TestRenderChecklist` row at `checklist_test.go:453-458`.
9. A failed run with an empty activity wait gives `failed at <row>, waiting on a resume`. Pinned by the `TestRenderChecklist` rows at `checklist_test.go:500-505` and `1005-1011`.
10. A blocked or failed run with a non-empty wait still gives `wait <reason>`. This is unchanged behaviour, pinned by the `TestRenderChecklist` row at `checklist_test.go:465-471`.
11. A done run gives `waiting on nothing`. Pinned by the `TestRenderChecklist` rows at `checklist_test.go:364-397` and others.
12. An unreadable status gives `waiting on nothing`. Pinned by the `TestRenderChecklist` row at `checklist_test.go:1178`.
13. A cancelled run gives `waiting on nothing`. The changed doc comment now states this, but **no test row** pins it.
14. A running run whose hook returns both a note and an error lets the note win. No row pins it, but the hooks in `reviewstatus.go` always return a zero note alongside an error, so this input cannot occur. No finding.

**Findings**

- **LOW**, consistency, `internal/loomcli/checklist.go:811` (`checklistWaitLine`). A cancelled run waiting on nothing has no test row. The diff's doc comment (diff line 103) now names "a done or cancelled run" as the only settled states that wait on nothing, while the new `default`-reaching `fmt.Sprintf` in the blocked/failed case sits right beside it. If `StateCancelled` were folded into that case, or the fall-through changed, no row would fail. Evidence: a grep of `checklist_test.go` finds no `StateCancelled` row, and `shedengine/status.go:29` defines `StateCancelled`.

**Tool calls**

- One grep of `internal/loomcli/checklist_test.go` for wait-line states and expected lines. I needed the rows for blocked, failed and paused with a wait, done, cancelled and unreadable, and the diff pieces show only the hunks that changed, not the unchanged rows.
