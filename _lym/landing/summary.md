# Run checklist no longer says "waiting on nothing" for an unsettled run

The last line of `lym loom checklist` often read `waiting on nothing` while the run was busy, so the run looked stuck.
`checklistWaitLine` drew that text for a running run with no wait note, including when reading the wait failed,
and for a paused run or a blocked or failed run with no wait text.

The line now reads:

| Run state | Wait line |
| --- | --- |
| running, wait recorded | `waiting <note>` (unchanged) |
| running, no wait recorded | `running <row>, no wait recorded` |
| running, wait read failed | `running <row>, wait unreadable: <error>` |
| paused | `paused, waiting on a resume`, followed by `: <pause reason>` when there is one |
| blocked or failed, with wait text | `wait <text>` (unchanged) |
| blocked or failed, no wait text | `<state> at <row>, waiting on a resume` |
| awaiting | unchanged |
| done, cancelled or unreadable status | `waiting on nothing` |

The `checklist` help text describes the new forms.

## Design decisions

- `no wait recorded` claims neither that the run is idle nor that no agent is working.
  An agent working its turn, or running tests of its own, records no wait, so the line cannot say what the row is doing beyond its name.
- A failed wait read was dropped silently and is now drawn on the line.
  The error's whitespace is collapsed, because a decode error can span lines and the wait line is one line of the frame.

## To check

- The cause of the observed case is not traced.
  A Finalize run's checklist (`checklistPoll` in `internal/loomcli/checklist.go`) showed `waiting on nothing`
  while `lym loom status` reported `Finalize: verify running 30s`.
  Both read the wait through `reviewWaitingFor`, and no difference in their inputs was found.
  The pane did not log the hook's result, so it is unknown whether it got an error or an empty note.
  This change does not show that the case is fixed: an empty note would now read `running Finalize, no wait recorded`,
  and an error would read `running Finalize, wait unreadable: <error>`.
- The new lines have not been watched in a live pane during a run.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
