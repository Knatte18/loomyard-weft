```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens. I ran one concrete case per decision, each step fed by the output of the step before it.

**Decisions walked**

- **D1, met.** Case: an untented run session `ly:t:darn` runs `lym sandbox lyt board list`. `Permits` passes on the environment's name, and the child runs in lyt's prime.
- **D2, met.** Case: a tented `board upsert` whose payload opens with `-`. The daemon places the caller by its pane, `--` precedes the payload, and cobra parses no flag. The request fits `maxRequestBytes` (1 MiB).
- **D3 release path, met.** Case: `board upsert`, then `board set-status` with null. `checkTaskCreation` passes through `sandboxOwnerRun`, `set-status` has no guard on the caller, and the sandbox's dobby takes the task.
- **D3 `board queue`, not met.** Case: payload `{"slug":"x","to":"first"}`. The child refuses every such caller (finding 1).
- **D3 `drift defer`, purpose met, one clause false.** Case: a slug blocked at Drift-Await. The reach check refuses, the new permit passes, and `Defer` writes the scope record. That record names no caller (finding 2).
- **D3 `loom resume`, met.** Case: a halted run with a go seed. The child starts the pusher, then the driver through `spawnDetachedDrive`, which strips the foreign name.
- **D3 `tender pause <slug>`, met.** The call is outside the caller's own reach, and the existing sandbox permit admits it.
- **D4, met.** Case: `--set deny_python=false` on `shuttle`. It is a Guard key, so it is refused before the child runs.
- **D5, met.** Case: an untented sandbox, `--set tenting=true --layer default`. `hubWriteRefusal` admits it through the permit, and the next write reads state on.
- **D6, met.** Case: `.lym/loom/driver.log` of a live task. `os.OpenRoot` follows the `.lym` link, and `loom/` is an admitted subdirectory.
- **D7, met.** Case: `board list` near the output cap. Two 8 MiB streams fit the client's 64 MiB `maxResponseBytes` in ordinary JSON escaping.

**Findings**

1. **BLOCKING, design**, `_lym/discussion/decision-record.md`, D3 Writes list (`board queue`), with D7's strand name.
   - **Summary:** the `board queue` row is dead. D2 admits only task strands, and D7 sets that strand's name in the child. `MoveInQueue` refuses every session that is neither the operator's nor an orch's, and it never asks the sandbox permit. Every brokered `board queue` therefore fails, with a way forward ("name the move to the orch") that does not serve a sandbox driver. This is the same fault that round 1 raised for `drift defer`. It also falsifies D3's Rationale that these verbs' own guards suit the admitted caller.
   - **Evidence:** `internal/boardengine/queue.go:130` holds the guard. `internal/boardengine/taskguard.go:42` (`isOperatorOrOrchSession`) has no sandbox branch, while `checkTaskCreation` at line 59 of the same file does. The refusal is also stated in the help of `queue` at `internal/boardcli/cli.go:515`.
   - **Fix:** either D3 says `MoveInQueue` also admits a caller its `sandboxOwnerRun` check permits, names `internal/boardengine/queue.go`, the verb's help and Scope, and adds the case to the smoke criterion; or D3 drops `board queue` and says queue order stays with the sandbox's orch or the operator.

2. **LOW, consistency**, `_lym/discussion/decision-record.md`, D3, the sentence "The deferral record names such a caller as the run's parent, as `callerBy` records every named caller."
   - **Summary:** the sentence is false. `drift defer` discards `callerBy`'s answer, and `Defer` writes only `awaited_at` and `deferred`. Only `drift amend` records who made the change. A plan writer would either assert a field that does not exist or add one the record never decided.
   - **Evidence:** `internal/driftcli/cli.go`, `deferCmd`: `if _, err := w.callerBy("defer")`. `internal/driftengine/verbs.go:63-66` is the write. `internal/driftengine/records.go:36` (`ScopeRecord`) has no caller field for a deferral.
   - **Fix:** drop the sentence, or say the deferral record names no caller.

**Tool calls**

1. `internal/creelengine/protocol.go` and `client.go`, line limits: my context lacked the response bound that D7's 8 MiB cap must fit.
2. A grep of strand-name guards in `internal/boardengine` and `internal/boardcli`: my context held only the `run_settings` guard.
3. `ScopeRecord` and `startPusher`: my context lacked the deferral record's fields and the resume's pusher start.
4. `internal/boardengine/queue.go`, `taskguard.go`, `park.go` and `runlock.go`: one hop past the grep, to read the guards' bodies.
5. The `queue` and `set-status` verbs in `internal/boardcli/cli.go`, and the callers of `IsRunAgentSession`: my context held only their `Use` lines.

I created no throwaway repository.
