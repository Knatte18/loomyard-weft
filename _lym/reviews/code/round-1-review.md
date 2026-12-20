---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go#decideRoute
    summary: once the deploy signs the release, the farm's update to it is dated anew by markUpdating and a farm-host call gets only farmcore.FarmFirstWait (2m) for it, so a call that waited for the release still fails when the farm's update takes longer, against the Goal's wait-then-run and the ReleaseWait doc's claim that the bound spans the farm's update
    fix: "In `decideRoute`'s grace switch (internal/gatecli/farmchoice.go), give a refusal whose `updating` is set the bound `farmcore.ReleaseWait` when the call has no local candidate (`e.noLocalCandidate()`) and is no release gate call, and keep `farmcore.FarmFirstWait` for every other call; update the `decideRoute`, `placeTier` and `farmdoc.go` grace lines to say so. Extend the row loop in `TestListenerLeaserFarm_AConnectedFarmThatTakesNoRunIsRefused` (internal/gatecli/farm_test.go) with a farm record whose `Down` is an update cause, `Updating: true` and `DownSince` 2×`farmcore.FarmFirstWait` ago, expecting `farmcore.RouteWait` for a farm-host `verify` call. If that widening is not wanted, instead reword the `ReleaseWait` doc in lymnet/farmcore/route.go:65-68 to drop the claim that it spans the farm's update, and name in docs/gate-farm.md that the farm's update after signing has `farmcore.FarmFirstWait`. Unverified: how long a farm's update after signing takes in practice; the bounds read are `ReleaseFetchBound` (lymnet/farmlisten/release.go:24) and `deployInstallBound` (lymnet/farmlisten/deploy.go:33), 10 minutes each."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmchoice.go#waitsOutRelease
    summary: the Goal's refusal when no deploy is in flight is not built; the 30-minute grace keys only on the listener's AwaitsOwnRelease mark, which also stands after a deploy whose release gate failed and exited, or after a lym installed by other means, so every farm-hosted call then waits the whole bound before failing, and the summary's claim that the mark is the window a deploy is in does not hold
    fix: "Either build a deploy-in-flight signal or narrow the claim. To build it: have tools/deploy/main.go write a machine-wide mark before `installBinary` and remove it once the release is signed or the deploy exits on any error (the release gate failure at tools/deploy/main.go:129-137 included), with its name declared in `lymdirs` per PATTERN-lym-files; have the gatecli side read it (`listenerLeaser.Farm` in internal/gatecli/farmroute.go sets `awaitsRelease` only while the mark stands, since PATTERN-network-module keeps lymnet from reading a lym path), so `waitsOutRelease` is false with no deploy in flight; add a row to the loop in `TestListenerLeaserFarm_AConnectedFarmThatTakesNoRunIsRefused` with the mark absent and the lack 2×`farmlisten.RedialGrace` old, expecting `farmcore.RouteFail` for `verify`. Unverified: where such a mark belongs among the existing state directories and whether a crashed deploy can leave it behind, which the mark then needs a liveness check for (a lock held for the deploy's life, as `lock` offers). Whichever way is taken, correct the first bullet of `## Design decisions` in _lym/landing/summary.md, which states the mark is the window a deploy is in."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmchoice.go:119
    summary: the placeTier doc comment still lists only the redial grace and farmcore.FarmFirstWait as the ages up to which a refusal holds the run, and omits the new farmcore.ReleaseWait for a lack of only this machine's own release
    fix: "In the `placeTier` doc comment at internal/gatecli/farmchoice.go:119, after the line `So does a refusal no older than the redial grace, or an update's or deploy's no older than farmcore.FarmFirstWait.`, add the line `So does a lack of only the release of this machine's own lym no older than farmcore.ReleaseWait, bar to a release gate call.`"
---

### [MEDIUM] The farm's update after the release is signed gets only the two-minute update grace

**Location:** `internal/gatecli/farmchoice.go#decideRoute`

**Issue:** After the deploy signs, its listeners restart and the farm reconnects; `report` then calls `markUpdating` (`lymnet/farmlisten/update.go:201`, or `fetchToKeep`/`deployRelease` in `deploy.go:315` and `:467-476`), which clears and restamps `DownSince` (`update.go:321-329`).
`listenerLeaser.Farm` reads that refusal as `updating` with `awaitsRelease` false, because `Down` is set (`farmroute.go:125`), so `decideRoute` gives it `farmcore.FarmFirstWait`.
A farm-host call that waited up to 30 minutes for the signing then fails when the farm's fetch, deploy or link push takes over two minutes, with no failing test: the symptom the board entry describes.
`farmcore.ReleaseWait`'s doc says the bound "spans that gate, the signing and the farm's update", which the code does not do.
The two-minute update grace predates the diff, but the Goal asks that the call wait for the release "to arrive and then runs".

### [MEDIUM] No deploy-in-flight check: the call waits out the whole bound after a deploy has ended

**Location:** `internal/gatecli/farmchoice.go#waitsOutRelease`

**Issue:** The Goal says the call refuses "only when no deploy is in flight, or the wait passes a bound".
`awaitsOwnRelease` (`lymnet/farmlisten/update.go`) reads production, own trust and no held release of the installed build, and nothing about a deploy.
A deploy whose release gate fails exits with lym installed and no release written (`tools/deploy/main.go:129-137`), and its own way forward is to fix, land and deploy again; every farm-hosted call of the runs that must land that fix now waits 30 minutes before failing, where it failed after the redial grace before.
Each new farm connection gives a fresh `Farm` with a zero `DownSince` (`state.go:260-267`), so a listener restart for any cause starts the 30 minutes again.
The failure text then calls the deploy "stuck short of signing", though it has ended.
The change description's first design bullet presents the mark as the window a deploy is in, which these cases disprove.

### [LOW] placeTier's doc comment omits the new release bound

**Location:** `internal/gatecli/farmchoice.go:119`

**Issue:** The comment names the redial grace and `farmcore.FarmFirstWait` as the ages up to which a refusal holds a run.
`decideRoute` now gives a lack of only this machine's own release `farmcore.ReleaseWait`, so a reader of `placeTier` sees an incomplete wait contract.

## Rejected

- `internal/beamsetting/beamsetting.go:136-141` `GateHostFarm` doc (code-affected-set, LOW): it summarises the host and never listed the refusal graces, the redial one included, so it stays true; the grace detail lives in `farmdoc.go` and `docs/gate-farm.md`, which the diff updates.

## Notes on the focus

- `DownSince` starts at the farm's Hello to the listener on the new build, since each connection builds a fresh `Farm`; a listener replacement, a reconnect or a second landing restarts it, and a farm already down for another cause has `Down` set, which makes `awaitsRelease` false and keeps the old grace. The bound holds per connection; F2 covers its restart once no deploy runs.
- The longer grace changes the route only for a call with no local candidate: a farm-host call that is not the release gate and is not an upkeep call with no `--host`, or a call on a kept-off row. Auto, farm-first and upkeep calls keep this machine as a candidate and are unchanged. The release gate keeps the redial grace, so it never waits on itself, and no other call is one the deploy waits on (`tools/deploy/main.go:129` runs only the release gate key).
- During the wait the caller sees the one `awaitPeers` line naming the listener's build cause; cancellation ends it, and a listener restart reads as an expected peer, so the wait goes on. A gate call under an agent runs in the detached runner the capped front joins, so the 30 minutes do not breach the keep-warm cap.
- The changed test pins a lack under the bound waiting and one past it failing for `verify`, and the release gate running here in both; the stuck-deploy cause text is prose for its reader and needs no test.
