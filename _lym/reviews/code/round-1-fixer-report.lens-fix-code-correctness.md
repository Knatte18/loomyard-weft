```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code in `postTriageHandOn`, `startTriageAgent`, the `daemon` struct field, and the new test `AStateWriteThatFailsAfterTheStartStopsTheAgentAndPostsTheLine`.

No findings.

Traced inputs:
- **`postTriageHandOn`, post succeeds and `UpdateState` fails:**
  - The field is set to the strand GUID and the triage event is recorded once.
  - On the next tick `HandOn` is still set, so `concludeTriageAgent` calls `postTriageHandOn` again.
  - The GUID matches, so it skips the render and the post and retries only `UpdateState`.
  - On success it clears the field and logs the line, so no second post and no second event.
- **`postTriageHandOn`, board read or `Post` fails:** it returns before the field is set, so the next tick retries the render and post as before. The existing test `AHandOnThatFailsIsRetriedAndItsNotesStayUnseen` still holds.
- **`postTriageHandOn`, a later agent:** the field is cleared after each success. A new agent with a reused GUID, such as the fake's `strand-1`, is not skipped wrongly.
- **`postTriageHandOn`, moved `recordEvent`:** it now runs right after the post, before the state update. This is correct because the line did post, and the event text no longer needs the line on a retry. Both callers, `concludeTriageAgent` and `oweTriageHandOn`, keep the same signature.
- **`startTriageAgent`, `RemoveTriageRecord` before the start:**
  - `RemoveTriageRecord` is a no-op on a missing record or lock directory.
  - It clears a record that does not decode, so `StartTriageRecord`'s `UpdateJSON` no longer refuses it.
  - Its error returns before any launch, so no strand starts. The caller falls back to posting the line, which is the documented failure path.
  - The state record holds no agent at this point, so the removal cannot orphan a live agent of this dobby.
- **New test:** the fixer's red-check removed `d.endTriageAgent(agent)` and the test failed with `strands stopped []`. With the line restored it passes. The state path is swapped for a directory only after the launch, inside the record lock, so `UpdateState` fails as intended and the later `ReadState` failures only log.
- **`loop.go`:** the new field is an unexported zero-valued string, so the `daemon` constructors need no change. The file stays at 999 lines.

Further tool calls: none, since my context already held every file and the gate results.
