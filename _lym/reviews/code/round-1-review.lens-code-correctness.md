```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff changes through a concrete input.

**Functions and branches**

- **`updater.begin`, drain branch** (`internal/farmserve/update.go:197`). Case: the scheduler is draining. It returns `nil, drainRefusal` before any other check, as before. Correct.
- **`updater.begin`, refused-for-good branch** (`update.go:200`). Case: the record lists build `c…` with a cause. It returns that cause and does not close the connection. The old code passed a zero `until` here, so it never called `closeAt` either. Behaviour is unchanged. Correct.
- **`updater.begin`, empty or missing record** (`update.go:200`, `99-106`). Case: there is no record file. `ReadJSON` returns the zero record without error, `refusal` returns "", and the update goes on to the pending check. Case: a corrupt record. It logs a warning and reads as empty, as before. Correct.
- **`updater.begin`, update asked for right after a swap.** Case: a record with no `Swapped` field and nothing pending. The update is taken at once, which is what the board entry asks for. Correct.
- **`updater.begin`, another update pending** (`update.go:203-208`). Case: `u.pending != nil`. The connection is added to `blocked` and refused, and `giveUp` closes it later. The check still runs under `u.mu`, after the refusal check, in the same order as before. So the farm still takes exactly one update at a time. Correct.
- **`updater.begin`, temp-file failure** (`update.go:209-213`). Case: `installDir` does not exist. It takes the `retryClause`, calls `closeAt(now+5m)` and returns the refusal. The diff leaves this unchanged. Correct.
- **`updater.swap`, success path** (`update.go:403-414`). The old swap-time write after the rename is gone. Nothing else reads `Swapped`: the only remaining `Swapped` references are `Options.Swapped`, a separate flag. Correct.
- **`updater.swap`, probe-failure path** (`update.go:382-389`). Case: the probe exits 5. It records the build as refused for good and returns the refusal with a zero `retryAt`, as before. Correct.
- **`updateRecord` decode of an older server's record** (`update.go:59-62`; `internal/state/state.go:139`). Case: `{"swapped":"2026-…","refused_builds":[…]}`. A plain `json.Unmarshal` ignores the unknown key, and `internal/state` never calls `DisallowUnknownFields`. Refused builds still read, and the next `changeUpdateRecord` drops the stale key. The summary's claim holds. Correct.
- **`Run` defaults** (`internal/farmserve/serve.go:176-179`). The `UpdateEvery` default is removed, and `Options.Now` is still defaulted (`serve.go:155`) for `retryClause` and `closeAt`. Correct.
- **`addressBelowEphemeralPorts`** (`internal/farmserve/update_integration_linux_test.go:116-128`). Case: two subtests call it concurrently. `LoadOrStore` is atomic, so they cannot get the same port. A port whose `Listen` fails stays registered and is skipped later, which only shrinks a large range. Correct.
- **Two-hub `TestUpdate` subtest, redeploy step** (`update_integration_linux_test.go:288-299`). Case: the farm restarts as `dirty` and redials before `first.stopListener()` runs. See finding 1.

**Findings**

1. **LOW, design.** `internal/farmserve/update_integration_linux_test.go:288-297`. With the gap gone, the first hub's listener can swap the farm back before the test stops it. It still offers `own`, which is the same bytes as `bin`, so its build is `built`. It stays up from the swap and restart until `first.stopListener()` at line 294. The restarted farm can reach it in that window and ask for build `built`, and `begin` now takes that at once (`update.go:200-225`). The test then passes only after an unasserted swap back to `built` and another forward to `dirty`, all inside `WaitState`'s one-minute deadline (`internal/testkit/farmkit/farmkit.go:129`). The outcome stays correct, but the subtest no longer guarantees the single update its name states, and the extra swaps make it slower and less predictable. Evidence: lines 284-297, where the release happens before the stop; `update.go:200-208`; `buildOf` at lines 33-48, which with an empty extra keeps the build id. Fix: stop or redeploy the first listener before `active.Release()`, so no caller of the old build is connected when the swap restarts the farm.

I found no other defects in the changed code.

Tool calls:
- Read `internal/state/state.go:127-160` and grepped `internal/state` for `DisallowUnknownFields`. The manifest showed `ReadJSON` only up to its call of `readJSONUnlocked`, not how that decodes.

No throwaway repositories were created.
