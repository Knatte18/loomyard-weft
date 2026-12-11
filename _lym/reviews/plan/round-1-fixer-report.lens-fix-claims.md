```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix added or rewrote against the code at HEAD.

**Findings**

- **MEDIUM**: card 1's two sentences about `Broker` contradict each other and fall short of the code.
  - Changed text: "`Broker` dials through `connect` and retries on that error alone, never on a `connLostError` from the exchange". The card's earlier sentence still says `Broker` sends "through `Call`".
  - Evidence: `connect` (`internal/creelengine/client.go:107`) and `exchange` (`:258` on a failed write, `:283` on a close before the answer) return the same `*connLostError` type. The claim is true only if `Broker` calls `connect` and `exchange` itself.
  - Evidence: I did not read `Call` (`:204` handles a `connLostError` there), so I cannot say whether it keeps the two origins apart for its caller.
  - Why it matters: the card now asks `Broker` to tell the two origins apart while also routing through `Call`. Reconcile the sentences in the card.
- No other findings. I checked these claims and they hold:
  - **`stepStopRunner`:** it is at `looparm.go:185`. Its callers are `looparm.go:163` and `:175`, which sit in `stopStepRuns` and `stopOrphanedStepRuns`, and `gotoresume.go:72`.
  - **Connection-loss lines:** `client.go:258` and `:283` are the post-write drops the card names.
  - **Webster:** `run.go:107` passes `Fresh: fresh`. The `:146` flag line was in the earlier read.
  - **Overview and creelcli:** `docs/overview.md:2683` is the shuttle verb list. `creelcli/cli.go` is 958 lines.
  - **Unrouted reed builders:** `areacli/inside.go:271` is `reedengine.New`. `loomcli/wiring.go:707` is `reedengine.New` and `:712` is `shuttleengine.NewRunner`.
  - **`loomPreRun`:** `arm.go:588` is `c.reed.Up()`, whose preceding comment says it serves `lym loom start` too.
  - **Constants and sibling card:** `shedrun.SelfRunID` is `"self"` (`runid.go:18`), and `shedverbs.UntilStopFlag` exists. `resumeCmd` exists in `resume.go`.
- **Not verifiable from code:** card 8's claim that the host runner's `loom-driver` kind skips the status strand, follow state and watchdog rests on the ahead-snapshot text. The card already marks it unverified. The snapshot's `loom-driver` bullet (`ahead/.../08-loom-broker-runner.md:67-70`) names none of them, which is consistent with the claim.

**Tool calls**
1. One Bash call that read the `stepStopRunner` greps, `client.go:250-286` plus its `connLostError` greps, the cited lines in `areacli/inside.go`, `loomcli/wiring.go`, `arm.go`, `overview.md` and `run.go`, and the `SelfRunID` and `resumeCmd` greps. I needed to check the new line citations against the code.

No throwaway repositories created.
