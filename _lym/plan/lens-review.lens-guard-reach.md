```yaml
lens: guard-reach
outcome: reported
```

Guard-reach review of every guard, refusal and branch the cards add. I found four defects; I list only those.

1. **BLOCKING** (Card 12 `signRelease` refusal and serial floor, D1). The deploy's own install step can wipe out the state this guard reads, so a first signed deploy is refused even though a farm is connected.
   - Card 12 reads hub farms "after the binaries are installed". Installing replaces `lym`, so the old listener's `draining` closure sees `binary.Replaced()`. That is `internal/gatecli#runFarmListen`, which reaches `listenerDrainCause`'s `DrainReplaced`.
   - With no active run, the listener stops within a few drain periods (`internal/farmlisten#hub.drainWhen`). `internal/farmlisten#hub.drop` then writes `Farms = []`, and the lock is released.
   - Card 9 keeps the Hello serials only on `Farm.ReleaseSerials`, so they leave the record along with the farm.
   - The result is that `readHubFarms` often finds no connected farm and refuses, and the serial floor taken from the Hello serials is lost.
   - Fix: read the hub farms before installing the binaries, or keep the last Hello serials on `State` (not on `Farm`) so they survive `drop`.

2. **MEDIUM** (Card 9 `offer`, which marks the farm down for a dev build or a refused serial, D6). A later write that card 9 does not guard clears the down mark.
   - `internal/farmlisten#hub.control` sets `held.farm.Down = state.Down` on every `FrameProvisionState`. A ready ProvisionState that arrives after the offer therefore clears the release's cause.
   - Gate runs then go back to the farm, although D6 says a refused serial keeps this machine's gate runs local until a newer signed deploy passes the probe.
   - Fix: keep the release's down cause in a separate field that the ProvisionState write leaves alone, or have `control` keep it.

3. **MEDIUM** (Cards 3 and 8, the own-key check in `Decide`, D6). The check misses a state card 5 allows.
   - `Trusted` sets `Trust.Own` only when there is a key and no pin. With a pin, card 3 returns the pinned key with `Own` clear.
   - `lym machine release key` refuses only a pin of *another* key (card 5), and `trust` can pin the machine's own public key. So a signer whose pin names its own key gets `Own` clear.
   - That signer then gets past the "never install an offered release" check.
   - Fix: `Decide` should compare the trusted key with the machine's own public key, or `Trusted` should set `Own` whenever they are equal.

4. **LOW** (Card 9, which holds off the drain's end until the install lock is released, D6). The wait covers only one of the ways the listener ends.
   - Card 9 makes only the stop path in `hub.drainWhen` wait for an install under way. `drainWhen` also returns at once on `ctx.Done()` (SIGTERM, or `runproc.EndRole` from `startFarmListener` or the card 10 replacing start). The forward give-up path in `internal/farmlisten#Run` ends the listener the same way.
   - On those paths the listener can end mid-install. D6 tolerates a partial install, but the "holding off its own drain's end" rule is not met there.
   - Fix: have `Run` wait on the install as well as on `serving`, or state in the card that this bound applies to the drain path only.

Tool call: I read `internal/planglyph/repo.go` `openRepo` to check whether card 6's probe can reach `TOC` outside a repository. My context lacked how `quarry.Open` treats its root; it raised no finding.
