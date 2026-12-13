```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix's change set for siblings, docs and set members left unchanged.

**Sets I left unchecked:** F23 (other comments describing only the in-process wiring) and F7 (other literal config keys, beyond the tier0 guards passing). F18's field consumers I checked only from context.

**Findings**

1. **MEDIUM. F6: the `IgnoreStrandNotListed` reclaims leave out weaver.**
   - `weaverengine/strand.go:347` `stopAttempt` still calls `runner.StopStrand(guid)` bare. It serves `resume.go:93` and `:103` (reclaiming prior attempts and the fixer) and `run.go:518` and `:591`.
   - `weavercli/wiring.go:43-64` hands it `access.Runner`, which is brokered in a tent.
   - A tented weaver resume or stop over an already removed strand therefore still fails with `StrandStopError`. This is the defect F6 describes.
   - The task-scope condition holds: these are same-worktree, same-slug strands.

2. **MEDIUM. F10: a brokered not-ready start loses the setup-screen classification and its way forward.**
   - `runBrokeredUngatedStart` returns `brokeredResultOf(result)` on `ErrNotStarted` and drops `err`.
   - `startBrokered` then builds only `"started no strand: ... ErrNotStarted"`. It never matches `ErrSetupScreen`, and `SetupScreen` and `StartError` stay empty.
   - In process, `RunGated` sets both from `err`, and `gatefixer`'s `markTransient` leaves a setup-screen start unmarked. In a tent the same start is marked transient, and the operator never sees the screen's way forward.
   - Before this change, the `failed` result carried that error text.

3. **LOW. F4: joining a live arbiter run ignores the new `Envelope` and `Report` fields.**
   - `decidestart.go` `liveRunToJoin` matches kind and target only, and the attempt for `loom-step`.
   - An arbiter call for a different stop, made while an earlier arbiter run is live, joins that run and gets the earlier stop's verdict. The request now names the stop, and the join does not compare it.

4. **LOW. F19: the `strandbroker/client.go` comments are stale.**
   - Lines 19 and 26 still say `retryCap` bounds only retries of an unreachable broker.
   - `Client.Broker` now also bounds each exchange with it.

**Tool calls**
- Grep of `weaverengine/strand.go`, `runplan.StopRecoveryStrands` users and `orchcli/tented.go`: the context listed these `StopStrand` sites without their bodies.
- Grep of `doc.go`, `pattern/` and `strandbroker/client.go` for wording about the changed behaviour: the context did not show those docs.
- Grep of weaver wiring and `stopAttempt` callers, plus the brokered section of `shuttleengine/doc.go`: needed to tell whether weaver runs brokered.

No throwaway repositories created.
