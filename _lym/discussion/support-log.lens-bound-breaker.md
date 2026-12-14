```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I tried to break every bound, guarantee, ordering promise and claim about existing code in the decision record.

**Findings**

1. **BLOCKING — D5 / Constraints (root cause): the record misses a second farm-swap path, the start script.**
   - D5 removes only the listener's update send.
   - `lym gate farm start` writes a start script that "first fetches the hub's server when the installed one is of another build". It runs while no server holds the install directory's lock, and then "takes the installed one's place" (`internal/gatecli/farmdoc.go`, `internal/gatecli/farmssh.go`).
   - Gate calls start the farm's server over SSH by themselves (`lymdirs.FarmStartStampName`).
   - Counterexample: the farm server exits or restarts, so it holds no lock. A gate call on OSL46, whose `lymfarm` is unsigned or older, then runs a start. That start installs OSL46's `lymfarm` and Neve is refused. This is the same flap, through a path no decision guards.
   - Fix: the start script installs only a release that is verified and newer, or it runs the installed server. The root-cause constraint should name this path too.

2. **MEDIUM — D4 farm pin and D3 "a machine that holds a key trusts its own public key": the farm's pin can flap.**
   - D4 has each `lym gate farm start` write the starting machine's pin, or its own public key.
   - Starts are automatic and come from every paired machine.
   - Counterexample: someone runs `lym machine release key` on OSL46, or OSL46 pins a stale key. Its next start overwrites the farm's pin, and the farm then refuses Neve's releases until Neve's next start. Neve's start overwrites it back, so the pin alternates the same way the binary does today.
   - An old-lym machine's start keeps the pre-change behaviour.
   - Fix: write the pin only when the farm has none, or from the operator's setup step. Alternatively, refuse a start whose key differs from the farm's pin and name it in the down reason.

3. **MEDIUM — D6: a crash between the two renames strands the machine, and the install condition cannot see it.**
   - D6 installs only when "the release's `lymfarm` hash differs from this machine's", and renames `lymfarm` before `lym`.
   - Counterexample: the process dies after `lymfarm` is renamed and before `lym` is.
     - The machine's build id, the `lymfarm` hash, now matches the farm's, so the listener leases runs.
     - The `lym` file never changed, so `selfexec` restarts nothing.
     - The condition is now false, so `lym` is never installed.
   - The same blind spot catches an old `lym` copied back by hand while `lymfarm` stays new.
   - Fix: compare every hash in the manifest, `lym` and the plugin tar included, against what is installed. Write the release record last and treat a missing or mismatched record as "not installed".

4. **MEDIUM — D6 refused serial against the migration Constraint: a missing pin is refused for good.**
   - The Constraint's order is hand deploy, then `lym machine release trust`.
   - If the listener connects between the two steps, the offer fails the signature check (no pin). D6 then "records the serial as refused so the offer is not retried".
   - Running `trust` afterwards does not help: serial N stays refused until the next deploy.
   - A transient probe failure is also final: Cortex holding the binary past D6's one-minute bound, or a full disk.
   - Fix: record a refusal only for a failed probe of a verified release. Do not record one for a missing pin or a check failure, and clear the refusals when `trust` changes the pin.

5. **MEDIUM — D1: "the serial grows without a counter to lose" breaks when the clock goes back.**
   - Counterexample: Neve's clock is set back by NTP correction, a wrong RTC or a VM snapshot.
   - The next release's serial is below the one held. The farm refuses it (D4, "above") and so does every receiver (D6, "at least").
   - No verb recovers from this.
   - Fix: the serial is max(now, last serial + 1), from the release directory. Alternatively, name the recovery.

6. **MEDIUM — Acceptance criteria, first bullet: the red-first test does not reach the bug through merge-base code.**
   - It sets up a listener "holding a verified release", which needs `lymrelease` (new). On the merge base the test does not compile, so it is not red.
   - Fix: start the farm on build A and connect a listener with an unsigned build B. On the merge base the farm swaps to B; after the fix it stays on A.

7. **LOW — D4 / D7: the record does not say which serial the farm reports while a swap is pending.**
   - D7 has the farm offer the release before its own swap, which waits for active runs.
   - A receiver that installed and reconnected then holds a serial above the farm's running build. If the Hello reports the running build, the receiver pushes the whole release back, about 100 MB, into an update already pending.
   - Fix: the Hello reports the highest release the farm holds.

8. **LOW — D6: the probe bound disagrees with the farm's.**
   - D6 has the probe wait up to a minute, while the farm's update probe allows 2 minutes (`updateProbeBound`).
   - The 10 s Cortex figure is a single anecdote.
   - Fix: reuse one bound.

9. **LOW — D7 "before any lease": the first gate call after an install runs locally.**
   - The guarantee holds, but the listener is itself a `selfexec` caller.
   - An install during the gate call that started the listener restarts that listener mid-call. The call sees a draining listener and falls back to local.
   - Fix: say so in D7's bound.

10. **LOW — D7: the listener start is refused inside a tent.**
    - `tools/deploy` starts listeners through a path that refuses a tent (`hubgeom.RefuseHubDaemonInTent`).
    - Fix: state that a deploy run from a tent writes the release but skips the push.

**Claims that held**

- D2: a static build runs on any x86-64 Linux C library. The build tried on Neve came out statically linked and ran; `netgo` and `osusergo` remove the NSS dependency.
- D3: a session that can write the config directory outside a tent can already replace `lym`.
- D4: a paired machine can replace the farm's server. This holds, and finding 1 shows the same path is also an unguarded swap.
- D4: the farm's pin is safe from runs, because runs mask the install directory (per the farm pattern's background file, `pattern/PATTERN-gate-farm.md`).
- D5: a down farm makes the gate call run locally, as the listener doc says.
- Size cap: a release of about 100 MB fits under `maxUpdateBytes`, which is 512 MiB.
- Root-cause constraint: the SHA-256 is checked only against the sender's own hash. Confirmed, though incomplete per finding 1.
- D6 machine lock with two hubs: the second listener sees matching hashes and skips. This holds once finding 3 is fixed.
- D5 migration over old frames: once the farm is new it refuses an old-lym listener's push. This holds on the listener path; finding 1 still breaks it.

**Further tool calls**

- Read the start of `internal/farmserve/update.go` and grepped `buildvcs`: needed the farm's probe bound, refused-build record and size cap, which my context did not have.
- Grepped `gatecli` farm files for install and previous: needed whether the start script replaces an installed server, which my context did not settle.
