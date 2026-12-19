```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix's changed code for wrong results, broken callers and new tests that pass with the defect in place.

**LOW: `internal/gitexec/hostgate.go`, `probeHostWithLsRemote` returns false when the carried gate's context ends**

A cancelled pass can now sleep out a host wait that a probe would have ended.

- **Case:** a pass's remote call meets a standing host wait while a pause covers the pass. The probe waits at the carried gate, and the pass is cancelled before the wait's `Until`.
- **What happens:** the probe returns false. `hostwait.Gate.Wait` (`internal/hostwait/hostwait.go:108-135`) then calls `g.Sleep(nap)`, which takes no context. Every later probe returns false at once while the pause stands.
- **Result:** the pass sleeps the rest of the host wait before it reaches the call's `NetworkContext` and returns `context.Canceled`, even if the host is up. Before F4 the ungated probe would have ended the wait.
- **Limits:** it needs a pause, a standing host wait and a cancel together, and the sleep is bounded by the wait. A pause longer than the remaining wait avoids it, because `remaining -= probeTook` falls to zero or below.

I found nothing else wrong:

- **F3:** the cancel's `%w` chain survives `HoldRemoteRefs`, `Fetch`, `FetchRecords`, `fetchRunForCatchUp` and `dobbyengine.CatchUp`.
- **F4 and the `Network` removal:** the changed signatures and the removal leave no caller broken.
- **F5 and F8:** both are correct.
- **New tests:** each failed under its break in the red-check runs shown in context.

Tool calls:
1. One grep over `hostwait.Gate.Wait` and `dobbyengine/catchup.go`: the context held neither how `Wait` treats a false probe (lock, sleep) nor whether `CatchUp` preserves a `FetchRun` error chain.

I created no throwaway repositories.
