```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out (fix-proposal lens).

**F1 — MEDIUM.** Changed text: the `PATTERN-pair-remote` line in `PATTERN.md`.
- **Summary:** the proposed wording did not fit the 280-character cap, and the shortened text weakens the constraint.
- **No actor:** "only local archive tags expire, once on origin" no longer says that only fabric housekeeping may delete one. It also drops "past retention", so a reader of the index alone could think any code may delete a local archive tag that origin holds.
- **Contradicts the background:** `pattern/PATTERN-pair-remote.md` "Archive tags are kept" says only `internal/fabricengine/housekeeping.go` deletes a local one, past retention.
- **A fitting form:** something like "archive tags stay; only fabric housekeeping expires local ones" names the actor. Its length still needs the `internal/pattern` test.

**F1 — LOW.** Changed text: the same line.
- **Summary:** to make room, "an unawaited background pusher" became "a pusher".
- **What is lost:** the index no longer says the pusher runs in the background with nothing waiting on it. No finding asked for that rule to change. The background file's header still says "one background pusher per target".

I built no breaking case for the other proposals carried out (F5, F6, F7, F8, F9, F10).

Throwaway repositories created: none.

Tool calls:
- Searched non-test Go for tag and ref deletion sites, to test F1's "only housekeeping.go deletes a local one"; my context held no such search.
- Read around `deleteLocalRef` in `internal/fabricengine/destroy.go`, the one other local ref delete found; its comment limits it to refs of a removed pair. I had not seen that span, and I did not check its callers.
