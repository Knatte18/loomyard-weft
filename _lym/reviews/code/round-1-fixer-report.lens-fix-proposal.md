```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind the findings fixed as proposed (F2, F3, F4, F5, F6).

**LOW**
- **Changed text:** `internal/tenting/tenting.go`, `Check` doc, the new F5 sentence "A mode it changes is restored once its test ends, so a check killed in between can leave an owner bit added."
- **Summary:** the next sentence, "The user's probing checks run one at a time, so none reads a mode another has changed.", no longer holds unconditionally.
- **Evidence:** a check killed between the two `chmod` calls in `opens` leaves the added bit on disk, and the next check reads that changed mode. The probe lock only separates checks running at the same time. The verdict stays the same, since the next check would have added that bit itself, so only the wording is wrong. Something like "none reads a mode another is still testing" would hold.

I found no breaking case for the proposals in F2, F3, F4 or F6.

Outside my lens (F1 was fixed differently): the `Check` doc lists a refused start and a shell that cannot run as `ErrRefused`, but does not mention the new case where the walk cannot run.

Further tool calls: none. No throwaway repositories created.
