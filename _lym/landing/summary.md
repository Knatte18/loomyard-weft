# Checklist wait line names the running row, not "waiting on nothing"

The checklist pane's last line said "waiting on nothing" while the run was busy or halted, so a working run looked stuck.
`checklistWaitLine` returned that line for a running run whose `Waiting` hook gave no note,
`checklistPoll` threw the hook's error away,
and a paused, blocked or failed run with no activity wait fell through to the same line.

## What changes

The wait line in `internal/loomcli/checklist.go` now reads:

- a running run with a wait note: `waiting <note>`, the text `lym loom status` reports under `waiting`, as before;
- a running run with no note: `running <row>, waiting on no gate, lock, verify or agent`;
- a running run whose hook call failed: `running <row>, wait unreadable: <error>`, so a hook that fails in the pane but not in `lym loom status` is visible rather than silent;
- a paused run: `paused, waiting on a resume`, followed by `: <pause reason>` when the status records one;
- a blocked or failed run with no activity wait: `<state> at <row>, waiting on a resume`; one with a wait keeps `wait <reason>`;
- an awaiting run: unchanged.

Only a done or cancelled run, or a status that cannot be read, still says `waiting on nothing`.
`checklistInput` gains `waitErr` to carry the hook's error into the frame.
The `checklist` verb's help text says what the wait line shows for a running run.

## Design decisions

- The fallback names the current row and says which waits it checked, rather than guessing at more detail:
  the status file records only the row name as the run's activity, and the hook already covers every wait `lym loom status` knows of.
- A paused, blocked or failed run waits on a resume, so it no longer reads as idle either.

## Tests

`TestRenderChecklist` expects the new line in every running, paused, blocked and failed row,
and adds rows for a failed hook read and a paused run with a reason.
`TestChecklistPoll_WaitLineKeepsTheNoteText` adds a row in which the hook fails.
These rows fail on the old code, which printed `waiting on nothing` for each of them.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
