```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the committed diff, tracing each changed function and branch.

**Functions and branches run, with the case used**

- `Bolt.PullThenCommitWritten(ctx, …)` (bolt.go:270): ran a carried gate with a cancelled ctx. The admission returns an error and nothing is fetched or written. The deferred `res.Mutations` is registered after the admission, so it does not run, and callers read `rec` directly. With a background ctx it waits at the installed gate as before. Correct.
- `coalescePush(ctx, …)` / `Bolt.Sync(ctx, …)` (coalesce.go:30, bolt.go:875): ran a cancelled carried gate. It returns the wrapped ctx error with no lock taken and step never run. With a live gate, the nested `bolt.Push(push)` inside step carries the same `push.Context`. `PushRecorded`'s `AdmitContext` then finds `admitted&gt;0` on the carried gate and passes at once, so there is no self-deadlock. Correct.
- `Bolt.PushRecorded` (bolt.go:856): ran SkipGit (returns before the admission) and nil `opts.Context` (`callContext` gives the background, so the installed gate is used). A cancelled carried gate gives a wrapped error with nothing pushed. Inside it, `retryBoltPush`'s `Admit` uses the installed gate, which the dobby has none of, so it passes. Correct, but see finding 1 for the state it leaves behind.
- `boardengine.networkContext(nil)` (sync.go:746): returns the background, so `AdmitContext` never sees a nil ctx. Every nil-able `Context` field is mapped before reaching a ctx parameter: `SetOwners` → `networkContext(req.Context)`, `RegisterMachine` → `networkContext(reg.Context)`, `syncBoard` → `networkContext(push.Context)`. Correct.
- `PullBolt(ctx, …)` with a cancelled gate: the wrapped error has no `ErrOwnerOriginUnreachable`. `startRefusal` then gives "cannot start …: context canceled". The `ReadRunPulled` and tendercli callers pass the background. Correct.
- `SetOwners` with `req.Context` nil, which is what beam and adopt send: behaviour unchanged. With a cancelled gate at the pull: nothing is committed and the error is returned. With the gate cancelled at the push after the commit: see finding 1.
- `pushOwnerAttempt` attempt 3: `syncBoard` with `opts.Context` either nil (mapped) or carried. Correct.
- `RegisterMachine` / `commitBoardWriteAndPush` with a cancelled gate: the pull admission fails, nothing is written, and dobbyengine/catchup.go:95 returns the error as is. A cancel at the push after the commit: same as finding 1.
- `registerThisMachine(ctx, …)` passes ctx into `Registration.Context`. Correct.
- `hubOwnerSeams(location, network)`: `network()` is evaluated at each call, after `armAt` set the gate at arm.go:317. The Pull and Set paths both carry it. Correct.
- `hubReadoptSeams` CommitFailed: `network()` is evaluated at the call, and a cancel error is not counted as owed (`IsPushOwed` false), so the error is returned. Correct.
- `battenCommitStatusDeps(…, network)`: Push passes `RunPush.Context`, and `PushRun` sets `options.Context` (handover.go:125). The seam, cancel and test callers pass the background. Correct.
- `driverDepsFor` BoardSync and `runRecordsDeps`: `c.networkContext()` is read after the gate is set. Correct.
- `armAt` early returns after `gateNetworkCalls` (refuseAtStart at arm.go:333, claimStart at 339, armSeed at 343): harmless for an in-process pass, but not for an in-process `StartFirstPass` caller (finding 2).
- `Board.writePushed`, `Board.Sync` and the hold writes with `context.Background()`: behaviour unchanged.

**Findings**

1. **LOW, design.** Location: `internal/fabricengine/bolt.go:860` with `internal/boardengine/ownerset.go:323`. A cancel at `PushRecorded`'s new entry admission strands the owner commit locally.
   - This covers the claim, the prime owner write and the registration. `pushOwnerCommit` returns `ownerPushError`, "the commit was kept locally and not pushed: … context canceled".
   - Unlike a failed push, which `pushJob.fail` records, the admission error comes back before `pushClassified` runs. So no failed-push record is written, and no pusher is started as `afterOwnerPush` would for a deferred claim.
   - The board stays ahead of origin until some unrelated later board push carries the commit.
   - Evidence: bolt.go:860–863 returns before pushClassified at line 866. ownerset.go:313–318 is the error return that never reaches `SpawnSync`. pushclassified.go:557 is where a failed push gets its record.

2. **LOW, design.** Location: `internal/battencli/arm.go:317`. A start refused in another process's address space now moves that process's gate slug.
   - `armAt` now calls `gateNetworkCalls` before `refuseAtStart`, `claimStart` and `armSeed`.
   - For a receiver with `inProcess == nil` that is not a hand pass, `SetGateSlug(slug)` moves the host process's installed gate to `slug` even when the start is refused. Such a receiver is `StartFirstPass`, which beam creation calls inside its own process.
   - Before the diff, only a start that reached `wire` moved it. After a refused first pass, that host's later network calls wait under the refused slug's pause entry.
   - Evidence: arm.go:317 vs 333/339/343; inprocess.go:151–153; cli.go:877–879; beamcli/deps.go:89.

No other wrong result, swallowed error or inconsistent failure state turned up in the changed code.

**Tool calls**

1. registrysetter.go 176–200, boltsquash.go 160–190, the dobbyengine `Register()` call site and gated calls in the `wire` body. I needed the rest of `commitBoardWriteAndPush`, the squash push's locking and how a Register error is handled, none of which the manifest held.
2. `pushJob.fail`/deferral in pushclassified.go and `SettleOwedPush`. I needed to check whether a failed or deferred push leaves a record that the admission-cancel path skips.

I created no throwaway repository.
