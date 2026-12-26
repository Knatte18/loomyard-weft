```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out, F1 through F7.

1. **MEDIUM** — `waitingRecordWayForward` (`internal/boardcli/intakestart.go`), the F4 wording "delete %s and retry; every edit of a waiting issue is then refused once".
   - **What is wrong:** the sentence is false for every `nameWaiting` caller, and following it can let unread text through.
   - **Case:** an issue is named at 10:00, read at 10:05 and edited at 10:10, then the record is damaged.
     `lym board intake start`, with no `named_waiting`, fails and says to delete the file and retry.
     The retry calls `NameWaiting`, which finds no time and records the retry's own time.
     A later vetted import judges against that time, so the 10:10 edit passes, not "refused once".
   - **Other callers:** an intake strand's read (`recordVerdicts`) and an unvetted import re-name the issue the same way.
     Deleting the file also drops `refused_at`.
   - **Where the sentence holds:** only when the retried command is the vetted import itself, or for issues the start gets in `named_waiting`.
   - **Possible change:** the way forward could say that no earlier reading of a waiting issue counts after the delete, and that the operator reads each one again.

2. **LOW** — `editsSinceReading`, the F1 rule `caller.strandName == ""` uses `refusedAt`.
   - **Case:** an issue is named at 10:00, the operator reads it at 10:05, and it is edited at 10:10.
     The orch's import at 10:15 is refused and records 10:15.
     Before the operator is told, or without having read again, they run the same import at a terminal.
     It is judged against 10:15, so the edited text is written as vetted.
   - **Standing:** a refusal printed to an agent still clears itself for the operator.
     The new `docs/security.md` text covers this only in general terms ("read the issue before the time judged against").
     This is the reviewer's own design, so it may be acceptable as a documented bound.

I built no breaking case for F2, F3, F5, F6 or F7.

I made no tool calls and created no throwaway repositories.
