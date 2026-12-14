```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: attack every bound, guard, ordering promise and claim about existing code in the decision record.

**Claims attacked**

- D1, the clock set back still yields a higher serial: holds while the release directory survives. With the directory lost, it breaks (finding 5).
- D1, the deploy refuses to sign with an empty release directory and no connected farm, but still installs: broken, because D6 then rolls the deploy back (finding 2).
- D1/D6, a plugin not installed counts as matching: broken by an interrupted mirror (finding 3).
- D2, a `lym` built on Neve runs whatever the C library: unproven. The record already says it is not observed and hands it to a Review criterion. Not a bound-breaker finding.
- D3, a machine with a pin trusts only the pin, and `key` refuses on a machine with another key's pin: held.
- D3, only a session outside a tent can replace the pin: broken as placed (finding 1).
- D4, first-writer pin, with `--repin` the only way to replace it: held for non-tented callers. The bound on `--repin` itself is broken (finding 4).
- D4, `lymfarm.previous` holds only an earlier release, so `restorePrevious` and the start script's fallback bring back only a release: held once every paired machine runs this build. Before that, a pre-change script's `install_fetched` moves the release server to previous and installs its own build (`internal/gatecli/pair.go:717-722`); D5 and the migration constraint state this bound.
- D4, the failed-release path (drop the release, bootstrap, re-push): held. A hub whose build was not refused bootstraps a verified `lymfarm` and pushes its release; a refused hub build stops with the way forward.
- D4, two listeners with the same newer release push at once: held. `updater.begin` blocks the second (`internal/farmserve/update.go:211-216`).
- D4, a refused release is not pushed again: held until a repin clears the refused records (finding 4).
- D5, the farm refuses any update that is not a verified, newer release: held.
- Constraints, "until then, the farm alternates between builds as it does today": broken (finding 6).
- D6, a step that dies part way leaves a differing hash, so the next offer installs again: broken for the plugin step (finding 3).
- D6, the machine-wide lock makes two hubs install once: held, since steps whose target already matches are skipped.
- D6, a hand deploy on a linked machine is replaced by the next release: held as stated, but it also hits the key-holding machine (finding 2).
- D7, today's start returns while a live listener matches: held (`pair.go:548-550`).
- D7, a replacing start with active runs leaves the old listener to drain and the next gate call starts the new one: held. The old listener drains on `binary.Replaced()` (`internal/gatecli/farm.go:188`).
- D7, a refused start lets the release reach the farm at the next gate call: broken for tented gate calls (finding 7).

**Findings**

1. **BLOCKING, design, `_lym/discussion/decision-record.md#D3`**
   - The pin, a receiving machine's whole trust root, goes in the per-user config directory beside `machine.json`. The tent guard does not cover that directory: `tentGuards` lists the per-user state directory, the lym binary's directory, Bolt's config and scratch directories and git paths, and no user config directory.
   - So nothing refuses a tent a write grant over the pin.
   - This departs from `PATTERN-lym-files`: state a confined session must not reach belongs under the per-user state directory, which tents are refused.
   - D3's bound ("A session that could write the config directory outside a tent could replace it") assumes a protection that nothing enforces.
   - The pattern leaves room to argue, since `machine.json` already sits in the config directory, but `machine.json` is no trust root.
   - Evidence: `internal/shuttleengine/tenterreach.go:82-87`; `internal/machinename/machinename.go:84` (`AbsoluteUserConfigDir`); `pattern/PATTERN-lym-files.md`, "Machine-wide state".
   - Fix: put the pin file and the refused-serial record under a `lymdirs` directory of the per-user state directory, guarded like the credential directory.

2. **MEDIUM, design, `_lym/discussion/decision-record.md#D1` (with D6)**
   - Counterexample: Neve's release directory is empty and no hub's record shows a connected farm. D1 says the deploy refuses to sign but "still installs on this machine and writes no release", so Neve now holds no verified release.
   - The way forward D1 names is `lym gate farm pair`, which starts the listener. The farm, still holding the older release R, offers R.
   - D6's install condition passes: own key, serial ≥ none, production-stamped, hashes differ. Neve's listener installs R over the fresh deploy and silently rolls the developer machine back.
   - The same happens after any unsigned production deploy on the key holder, such as one run where the key cannot be read.
   - Evidence: `decision-record.md` D1 lines 65-67; D6 lines 181-184 and 201.
   - Fix: a machine that holds a release key never installs an offered release; or an unsigned production deploy on a key holder writes a marker the install condition honours.

3. **MEDIUM, design, `_lym/discussion/decision-record.md#D6` (with D1)**
   - Step 2 uses "the mirror `tools/deploy` uses". `mirrorFiles` runs `os.RemoveAll(target)` and then `os.MkdirAll`.
   - Counterexample: an install that dies between the two calls, or whose `MkdirAll` fails, leaves the cache version directory absent.
   - D1 and D6 count an absent plugin as installed-matching. Once the binary steps finish, the machine holds a verified release with the `ly` plugin gone, and no later offer restores it.
   - This breaks D6's claim that a step dying part way leaves a differing hash.
   - Evidence: `tools/deploy/main.go:315-320`; `decision-record.md` D1 lines 71-72; D6 lines 185, 192 and 198.
   - Fix: decide "installed" from something the mirror does not delete, such as Claude Code's installed-plugins record, or mirror into a temporary directory beside the target and rename it into place.

4. **MEDIUM, design, `_lym/discussion/decision-record.md#D4`**
   - `--repin` is a new flag on `lym gate farm start`. `runFarmStart` refuses in a tent only when no listener is live, so a tented session with a live listener can repin.
   - Every repin, even one to the same key, clears the farm's refused records.
   - Listeners holding a refused release then push it again, and the farm repeats the hold, swap, probe failure and rollback cycle, holding new grants each time.
   - D4 bounds `--repin` only by "any paired hub on a linked machine". It states neither the tent reach nor this re-push.
   - Evidence: `internal/gatecli/farmssh.go:571-578`; `decision-record.md` D4 lines 116-120 and 153.
   - Fix: `--repin` refuses in a tent through `hubgeom.RefuseHubDaemonInTent`, and a repin to the key the farm already pins changes nothing.

5. **LOW, design, `_lym/discussion/decision-record.md#D1`**
   - Counterexample: Neve's release directory is lost and its clock is behind, while the farm holds no release (after the failed-release drop or a lost install directory), so its Hello names no serial.
   - The deploy signs serial N, below OSL46's installed S.
   - OSL46's listener holds S, which is above the farm's none, so it pushes S. The farm swaps to the older build and offers S, and Neve installs S over N, since S ≥ N.
   - D1's fallback reads only the farm's Hello, never a receiver's serial.
   - Evidence: `decision-record.md` D1 lines 59-64; D4 lines 122-127; D6 line 182.
   - Fix: listeners report their machine's installed serial too, and the farm's Hello names the highest one it has seen.

6. **LOW, consistency, `_lym/discussion/decision-record.md#Constraints`**
   - "until then, the farm alternates between builds as it does today" is false for a machine already on this build.
   - D5's listener no longer sends its `lymfarm`, so a machine that took the hand step and holds no release is down for the farm, not alternating.
   - Two machines hand-deploying the same commit also get different `lymfarm` hashes: `buildCommand` passes no `-trimpath`, so the build embeds each machine's own paths.
   - Evidence: `decision-record.md` lines 159-161 and 247; `tools/deploy/main.go:148`.
   - Fix: state that until Neve's first signed deploy, a hub on this build whose `lymfarm` the farm does not run runs its gates locally.

7. **LOW, design, `_lym/discussion/decision-record.md#D7`**
   - "the release then reaches the farm at the next gate call" does not hold for a tented gate call.
   - `ensureFarmListener` reaches `startFarmListener`, which refuses inside a tent. On a hub whose gate calls run tented, the release waits for an untented start.
   - Evidence: `internal/gatecli/pair.go:521`; `internal/gatecli/farmroute.go:358-363`.
   - Fix: say "at the next untented gate call or `lym gate farm start`".

**Tool calls**

1. Read `.claude-plugin/marketplace.json`, the history of its version field, and tent-guard references to the config and credential directories: I needed the plugin set, how often the version changes, and the tent guard, which the manifest lacked.
2. Read `internal/shuttleengine/tenterreach.go:55-120` and the users of `CredentialDirName`: I needed the paths tents may not write, to test D3's bound.
3. Grepped for where `machine.json` lives: D3 places the pin beside it.
4. Grepped for `machine.json` across `internal/`: to confirm it is `machinename`'s file in the per-user config directory.
5. Read `machinename`'s config-directory resolution and the arguments `tentGuards` gets: to check whether that directory is among the guarded paths.

I created no throwaway repository.
