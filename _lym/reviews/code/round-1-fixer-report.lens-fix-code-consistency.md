```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (F1–F4) against its surroundings.

Findings whose set I left unchecked: none.

1. **MEDIUM** — `internal/reedengine/serverlock.go`, `acquireServerLock` doc (F4): "Every teardown that may end the server holds it from its session check through the kill-server that check decides" claims more than the code does.
   - `StopServer` (`internal/reedengine/stopserver.go:16-32`) runs `kill-server` with no server lock and no session check.
   - The review's Rejected list keeps that behaviour as by design, so the sentence is what needs narrowing, for example to "Every teardown that ends the server only when no session is left holds it ...".

2. **LOW** — `internal/reedengine/endsession_integration_test.go:65`, subtest `AbsentSessionTouchesNothing` (F3 twin): the name still carries the claim F3 removed from the `EndSessionByName` doc.
   - An absent session does create the hub logs directory and `reed-server.lock`.
   - The subtest asserts only that no kill ran and that both sessions remain, and the test's own doc says "An absent session gets no kill." A name such as `AbsentSessionGetsNoKill` would agree with both.

Everything else I checked agrees: no reference to the removed `reapSessionVia` remains, and the `ReapSession` doc, `doc.go`, the `_lym/landing/summary.md` span and the `pairteardown` caller still match the code.

Throwaway repositories created: none.

Tool calls:
1. Grepped for "touches nothing" claims and `reapSessionVia`: my context had no search for the old wording or the removed name after the edit.
2. Grepped for server-lock statements: needed to rerun F4's set after the edit.
3. Read the integration subtest, the `pairteardown` caller and `endServerWithoutReedSessionLocked`: my context held only grep lines or the review's mention of them.
4. Grepped `kill-server` sites and read `StopServer`: needed to test F4's "every teardown" claim.
