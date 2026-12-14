```yaml
lens: way-forward
outcome: reported
```

Way-forward lens on the farm-release-swap plan: for each refusal, stop, reset or recovery step a card adds, does its named next step progress from the state it leaves?

**Findings**

1. **BLOCKING** — Card 6, start-script release branch, previous-server fallback: the fallback refuses the *wrong* release at every later start.
   The branch runs `"$previous" farm refuse-release` (which turns the previous-release record into the stored release) and then execs `$previous` in place.
   It never moves `lymfarm.previous` back to `$server`, as `restorePrevious` does (`internal/farmserve#restorePrevious` renames previous → `RunnerBinary`).
   So the failed `lym` stays at `$server` and `release_sig` still exists.
   At the next start (a reboot, or `lym gate farm start`) the installed probe fails again and the refuse mode runs again; `RefuseStoredRelease` (card 3) then records the stored release's build and serial as refused — which is now the earlier, good release — and, with no previous-release record left, drops it.
   The good release is refused, its holders never push it again, and the farm holds none; the way forward D4 names ("the farm then holds that earlier release again") does not hold past one start.
   Fix: the branch puts the previous server back at `$server` after the record is written, as `restorePrevious` does, or refuses only when the stored release's `lym_sha256` equals the installed server's hash.

2. **MEDIUM** — Card 6, installed release fails its probe with no previous server (D4): the refusal is often never recorded.
   The record is written only when a fetched hub build passes its probe (`refuse-release` before `install_fetched`).
   It is never written when no candidate answers; when the hub's build equals the failed release's `lym` (no early fetch is tried, and the late `[ -z "$tried" ] && fetch` path uses `mv -f`, not `install_fetched`); or when the fetched build also fails.
   The stops those paths reach ("fix each cause named above", "check that the hub's machine is up") do not progress: the failed release stays stored and `release_sig` stays, so every later start repeats the same branch.
   D4's "stops when the starting hub's build is the refused one, way forward a newer signed deploy" is unreachable here, since the record was never written.
   Fix: run the refuse mode with the installed `lym` itself first — its probe failed for a cause other than the machine, so `lym farm refuse-release` may still run — and keep the after-fetch write as the fallback, adding it to the late `mv -f` path too.

3. **MEDIUM** — Card 7, `--repin` on an unlinked machine: success is reported silently and a stale trigger is left.
   `MarkRepin` writes the mark; `hub.repin`/`hub.report` send nothing when the machine is unlinked; `AskRepin` answers success and `runFarmStart` reports `started: true`.
   No refusal names the missing key or pin (way forward `lym machine release key` or `lym machine release trust`).
   The mark is removed only when a Hello names the machine's key as the pin, so it stays indefinitely, and once the machine later becomes linked, the next connection repins the farm with no operator request at that time.
   Fix: refuse `--repin` when `lymrelease.Trusted` reports the machine unlinked, before the mark is written.

4. **LOW** — Card 3, `restorePrevious` when `RefuseStoredRelease` fails: no next step is named — neither whether the previous binary is still restored nor what the swapped start returns.
   The script's refuse mode stops with a way forward, but the Go path is silent; if it restores anyway the record is missing, and if it exits nothing names "free the install directory".

5. **LOW** — Card 6, a `RefuseStoredRelease` that fails part way: `lymrelease.WriteRelease` removes the signature first (`internal/lymrelease/release.go` `WriteRelease`).
   A failure after the update-record write while writing the previous record as the stored release can leave no `manifest.sig`.
   The script stops with "free the install directory…, then start the farm again", but the next start then sees no `release_sig`, takes today's fetch path and replaces a release server with the hub's build, which D5 forbids.
   The named next step does not return the farm to holding a release.

6. **LOW** — Card 2 step 4, the refusal cause: `refusedReleaseCause` (`internal/farmlisten/release.go`) reads "this machine refused the release… way forward: a newer signed deploy whose `lym` passes the probe on this machine".
   For a serial the farm refused, the probe failed on the farm machine, not this one, so the cause names the wrong machine.
   A farm-side cause is needed (for example "the farm on <machine> refused release <serial>: <cause>; way forward: a newer signed deploy whose `lym` passes the farm's probe").

7. **LOW** — Card 6, the refused-pairing-build stop: the stop applies whenever the farm holds no release, including farms of hubs where no machine holds a release key, whose record entry may be an old update-probe refusal.
   "A newer signed deploy on the key-holding machine" is then a step no machine can take; the way forward should also name a new hand deploy of the hub's lym.

No further tool calls were made.
