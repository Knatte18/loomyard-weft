```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. For each guard, refusal or branch the cards add, I traced whether its state can occur from a real entry point and whether the guarded site recurs on a path the card leaves unguarded.

**Per guard, reachable or not**

- Card 2, `Verify` refusals (bad signature, another key, undecodable manifest, another platform): reachable from any offer.
- Card 2, `ReadRelease` reporting false on an empty directory: reachable on a first deploy or a new receiver.
- Card 2, `WriteRelease` writing the manifest last so a reader "never sees a manifest whose tar is missing": reachable on a first write only. When a release is replaced, the site recurs unguarded (finding 6).
- Card 3, `Trusted` rows and `WritePin`/`ClearPin` clearing the refusal: reachable.
- Card 4, `Holds` branches and `PluginInstalled` naming or not naming the plugin: reachable.
- Card 5, `key` and `trust` refused in a tent, `key` refused under a pin of another key or any pin while no key exists, `trust --clear` refused with positional arguments, an unparsable key: all reachable through `deps`.
- Card 6, the probe's parse or table-of-contents mismatch exiting non-zero: reachable on a broken userland.
- Card 6, `PersistentPreRunE` skipping repository resolution for the probe: reachable.
- Card 7, both ends dropping an unknown frame: holds. farmlisten's `control` switch has no default (`accept.go`), and neither does farmserve's (`connection.go:118`, cases end at `FrameUpdateChunk`).
- Card 8, `Decide` no install for no trust, failed verify or own key: reachable.
- Card 8, `Decide` older serial, refused serial, dev, current and install: reachable on a linked receiver. A dev listener on an unlinked machine never reaches the dev branch, because no-trust is decided first; that is a fidelity question for the handler.
- Card 8, `Install` re-checking after it takes the lock: only the signature is re-checked. The serial floor and refused record that `Decide` guards recur unguarded inside `Install` (finding 2).
- Card 8, step 1's commit check (printed commit against the manifest's): reachable. `buildvcs.Running().Revision` and `git rev-parse HEAD` are both the full SHA in production.
- Card 8, the skip of a step whose target already matches: reachable for steps 1, 2, 3 and 5. Step 4 has no comparable value (finding 5).
- Card 9, an offer dropped while a fetch or install is under way: reachable if the farm offers twice on one connection.
- Card 9, abandon on an unknown part or a wrong offset: reachable on in-order delivery, but also on a well-formed stream if chunks are handed off per frame (finding 3).
- Card 9, abandon on the fetch bound or a dropped connection: reachable.
- Card 9, `ReleaseDown` keeping the farm from taking runs: not reached. The lease check reads only `Down` (finding 1).
- Card 9, `ReleaseDown` across reconnects: the guarded state recurs unguarded after each new Hello (finding 4).
- Card 9, `drainWhen` and `Run` waiting for an install under way: reachable on the listener's own drain and on SIGTERM. It is bypassed by `EndRole`'s SIGKILL from a replacing or config-changing start (finding 7).
- Card 10, `ReplaceListener` decisions (farm off, ordinary start, end and start, leave): reachable. After a signed deploy, the replacing start runs before the binary watch has fired, which takes two consecutive stats over 1–8 s, so the old listener is still live with a differing digest, and end-and-start is reached.
- Card 10, the claim that `startFarmListener`'s drain wait is never reached from the new verb: holds on the paths read, since leave covers every live listener with active runs.
- Card 10, the tent refusal through `hubgeom.RefuseHubDaemonInTent`: reachable.
- Card 12, the refusal on an empty release directory with no connected farm: reachable on a first signed deploy with no farm connected. The hub read happens before the install drains the listener, so the record still holds the farm.
- Card 12, a keyless deploy proceeding as today: reachable.
- Card 12, a hub whose config does not load being left out: reachable.
- Card 12, a refused or failed start printed without failing the deploy: reachable.

**Findings**

1. **BLOCKING · consistency** — `09-listener-release.md` (`State.DownReason`, `ReleaseDown`)
   - Card 9 makes a farm with a release cause take no run by putting `ReleaseDown` ahead of `Down` in `State.DownReason`. The lease guard never reads `DownReason`: `hub.newRelay` refuses only on `held.farm.Down`. A dev or refused verdict therefore still lets every gate call lease the farm, against D6's "until which its gate runs stay on its own machine".
   - `DownReason` is read only by status, the SSH-forward error and the throttle bar. `listenerLeaser.Farm()` reads neither field.
   - Evidence: `internal/farmlisten/relay.go:119-121`; `internal/gatecli/farmroute.go:68-100`; `internal/gatecli/farm.go:475`.
   - Fix: card 9 edits `internal/farmlisten#hub.newRelay` to refuse on `ReleaseDown` too, and its test row asserts a refused lease, not only `DownReason`.

2. **BLOCKING · consistency** — `08-release-install.md` (`Install`)
   - `Install` takes the machine-wide lock and only "verifies again". `Decide`'s guards (serial at least the release directory's, the refused record, `Holds`) are not re-run under the lock.
   - Two hubs' listeners can decide on different offers, serial N and N+1, before either takes the lock. The N+1 install runs first; the N install then passes the signature check and renames an older `lym` and `lymfarm` over the newer ones. That breaks D6's "serial is at least the installed release's".
   - Evidence: card 8 Intent, `Install` bullet; D6's install condition.
   - Fix: `Install` re-runs the whole `Decide` under the lock and returns without action unless the verdict is install.

3. **MEDIUM · consistency** — `09-listener-release.md` (`hub.control`, `hub.receiveChunk`)
   - `control` hands each `FrameReleaseChunk` to `receiveChunk` "aside from the mux's reader". `Mux.Serve` delivers frames one at a time in order, but a hand-off per frame (a goroutine per chunk) loses that order.
   - The guard "offset is not the part's spooled length → abandon" would then fire on a well-formed stream.
   - Evidence: `internal/farmwire/mux.go:46-61`.
   - Fix: the card states that chunks go through one ordered queue consumed by one goroutine, or that chunks are appended on the reader, since a file append is short.

4. **MEDIUM · design** — `09-listener-release.md` (`Farm.ReleaseDown`)
   - The release cause lives on the per-connection `Farm`, which `greet` rebuilds from each Hello with no `ReleaseDown`. A listener restart likewise writes a fresh record from `Run`.
   - After any reconnect or restart, a refused or dev machine is up again until the farm's next offer arrives. Even with finding 1 fixed, the guard does not cover that window. The persisted refused record is never consulted at `greet`.
   - Within one connection, nothing ever clears `ReleaseDown`, for example after `trust` replaces the pin.
   - Evidence: `internal/farmlisten/accept.go:186-210` (greet), `221-222` (hold); `internal/farmlisten/run.go` (fresh record).
   - Fix: the card states when the field is set, kept and cleared: seed it at `greet` from `ReadRefused` and the build channel, and clear it on a no-install or current verdict.

5. **LOW · consistency** — `08-release-install.md` (`Install` step 4)
   - The step-skip guard is "target already hashes to the manifest's value". The manifest holds no hash of the release directory, so step 4's skip condition is undefined.
   - Evidence: card 2 `Manifest` fields; card 8 Intent.
   - Fix: the card names step 4's comparison, for example the release directory's manifest bytes equal to the offered ones.

6. **LOW · consistency** — `02-release-manifest.md` (`WriteRelease`)
   - "Manifest last, so a reader never sees a manifest whose tar is missing" holds only for a first write. When a release is replaced, a death after the tar and signature renames leaves the new tar and signature beside the old manifest. That signature fails over the old manifest, and the tar belongs to another release, which a later carrier of the release directory would read.
   - Evidence: card 2 Intent, `ReadRelease`/`WriteRelease` bullet.
   - Fix: write into a fresh sibling directory and rename it over, or have `ReadRelease` verify the tar's tree hash and the signature together.

7. **LOW · design** — `09-listener-release.md` / `10-replacing-start.md` (the install wait at the listener's end)
   - The wait for an install under way covers the listener's own drain and SIGTERM. `runproc.EndRole` sends SIGKILL 5 s after SIGTERM, though, and both `replaceFarmListener` and `startFarmListener` call it whenever the record shows `ActiveRuns == 0`, which never counts an install.
   - An install with a probe of up to two minutes can therefore be killed part way, bypassing D6's "holding off its own drain's end until the lock is released".
   - D6 tolerates a part-way install, so nothing corrupts, but the card's "the listener ends only once the install lock is released" does not hold on this path.
   - Evidence: `internal/runproc/end.go` (endGrace 5 s, then SIGKILL); `internal/gatecli/pair.go` (`startFarmListener`'s `EndRole`).
   - Fix: record the install under way in the state record and have `ReplaceListener` and `startFarmListener` treat it like an active run.

**Tool calls**

- One Bash call read farmserve's `connection.go` control switch, to confirm the claim that it drops unknown frames, which the manifest's reading lacked. The same call read `internal/runproc/end.go`'s SIGTERM-then-SIGKILL grace, which only the `EndRole` signature in my context showed.

No throwaway repository was created.
