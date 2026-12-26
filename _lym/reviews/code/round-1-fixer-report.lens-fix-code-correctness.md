```yaml
lens: fix-code-correctness
outcome: reported
```

Task: I checked the correctness of the code this round's fix changed, lens fix-code-correctness.

**MEDIUM**: `waitingRecordWayForward` in `internal/boardcli/intakestart.go` says "delete <path> and retry; every edit of a waiting issue is then refused once". That is false when the failed call was one that names issues.

- **Case:** the record holds malformed JSON and `lym board intake start` runs with no payload. `nameWaiting` fails and prints this step.
- **After the delete:** the retried start reaches `NameWaiting` on an empty record. It records every untrusted open issue that `leave.NamedWaiting` does not hold at the retry's `readAt`.
- **Result:** `editsSinceReading` then judges edits against that time. An edit made between the operator's reading and the retry is not refused at all, so a later vetted import writes it unread.
- **Other naming paths:** a retried unvetted import and an intake strand's read behave the same way through `nameWaiting`.
- **Where the sentence holds:** only when the retried call is the vetted import (the `editsSinceReading` error), or for issues a start leaves out through `named_waiting`.
- **Fix direction:** say that after the delete, a reading from before the retry does not count, so the operator reads each waiting issue again. The review's F4 proposed the current sentence.

No other findings:

- **Refusal and naming logic:** I traced these inputs and found no wrong result:
  - the operator's repeat of a refused import;
  - an agent's blind repeat;
  - an agent passing a stale or current `reread_since`;
  - a new edit after a refusal;
  - a refusal that is only a count mismatch;
  - a naming after a refusal of a never-named issue;
  - a failed `RecordRefusal`;
  - a missing `Date` header, which only makes the check stricter.
- **Callers:** the parent's `go vet` and gate passed after `RestartReading` and `ReadableSince` were replaced.
- **Tests:** the parent's two break runs show each added row failing with its defect in place.

I made no tool calls and created no throwaway repository.
