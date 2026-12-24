```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of the code this diff changes. I ran no tests.

**Functions and branches, with the case run**

| Function or branch | Case run | Result |
|---|---|---|
| `farmcore.ChoosePeer` | nil entries; own entry alone; not joined; not sending; one blocking plus one not farming; all blocking; unsorted record | Correct. `slices.Clone(nil)` is safe, own entry alone gives `PeerNoneLinked`, and `Live` is sorted by name. |
| `resolvePeer`, `choosePeerFarm` | machine name, dirs or record read fails | Correct. The error reaches `RecordError`. |
| `peerCause`, `noFarmCause` | every remaining `PeerBar` | Correct. No bar reaches the panic. |
| `startFarmListenerUnderStartLock` | config load removed, config broken | Correct. The started listener loads and refuses it itself. |
| `ownOffer`, `sendsTo` | empty origin; bad package name; empty token; nil listener; `Send` false; peer blocks us or does not farm | Correct. No farm connection without `Send`, `Farms` and no block. |
| `hubFactsReader.Hubs` | farm off; unreadable config | Correct |
| `warnUnknownKeys`, `warnKeptRetiredKeys` | empty file; machine file with `farm.slots` and `farm.peers`; second load; key held as a mapping; standalone worktree | Correct load and unset text. A default file that also holds another unknown key is finding 3. |
| `decodeConfig` | malformed retired values | Correct. They are no longer decoded. |
| `FlagFarmEnabledEveryFarm` | absent file; empty bytes; `farm:` null; `enabled` false; `enabled: true`; malformed YAML; env marker | Correct except the env marker, finding 4. |
| `farmMachineDir`, `farmHostDirName` | IPv6 host; machine name | Correct |
| `recordFarmMachines` | no directory yet; current record; unreadable record; empty destination | Correct. `state.ReadJSON` creates no directory, so the later rename has a free target. |
| `adoptFarmMachineDir` | no old directory; old record with no `ssh`; renamed peer; two callers racing; target exists; list fails | Correct for a call that starts afterwards. A run already waiting is finding 2. |
| `pickFarmMachine`, `hubFarmMachines`, `record`, `reachedAt` | no machines; unknown name; unreadable record | Correct |
| `FarmMachines` | unreadable record; record with no `ssh` | Correct. The address is empty and the template drops "at". |
| `connectedRow` | no paired row; two paired rows; one paired row with another peer connected | Wrong in the last case, finding 1. |
| `runList`, `keptOffStays` | machine name fails; nothing kept off | Correct |
| `unnamedHubWayForward` | hub not yet named | Correct |

**Findings**

1. **LOW, design, `internal/hubview/farm.go`, `connectedRow`.** The hub view can put the connected farm's slots and holders on the wrong machine.
   - Input: the hub has two live peers, own-user `alpha`, which has no destination and so no machine record, and farm-user `septim`, the only paired row. The connected farm's `host` is `alpha`.
   - `len(paired) == 1` returns `septim`'s row without comparing names, so `septim` shows as connected with `alpha`'s slots. The `Elsewhere` branch is never reached.
   - Every linked farm is now live, so this mix no longer needs a peer list. Rows now carry machine names, so the name comparison can decide alone.
   - Fix: match by name even with one paired row.
   - Evidence: `connectedRow` and its caller at `internal/hubview/farm.go:226-229`; `recordFarmMachines` in `internal/gatecli/farmmachine.go` skips a peer with no destination.

2. **LOW, design, `internal/gatecli/farmmachine.go`, `adoptFarmMachineDir`.** Moving the directory fails the farm request of a run that already waits for the throttle slot there.
   - Input: a throttle is on, and run A polls `<old dir>/<slot lock>`. Another gate call then renames the directory, after the upgrade or after a machine rename.
   - A's next `lock.TryAcquireWriteLock(path)` has no parent directory. `holdThrottleSlot` tests `err != nil` before `!holds()`, so A gets "take this machine's slot on the throttled farm machine" as an error although the throttle still holds.
   - I inferred the missing-directory error from `state.ReadJSON`'s contract on absent lock directories; I did not run it.
   - Evidence: `holdThrottleSlot` and `requestFarmLease` in `internal/gatecli/farmthrottle.go`; `internal/state/state.go:100-116`.

3. **LOW, design, `internal/configengine/config.go`, `warnUnknownKeys`.** The two warnings for one default file contradict each other.
   - Input: a hub file holding `guard_tier` and `farm.peers`, the case `TestLoadConfig_DropsIgnoredEntriesWithAWarning` builds.
   - The first warning keeps `farm.peers` until no older build reads the file. The second, for `guard_tier`, says to run `lym config reconcile --layer default --apply`. That runs with `PruneUnknown: true` and removes `farm.peers` as well.
   - Fix: when the file also holds a kept retired key, name the unknown keys' own `--unset` instead.
   - Evidence: `warnUnknownKeys`; `internal/configcli/hubwide.go:324`; `yamlengine.Prune` removes every unit the template lacks.

4. **LOW, design, `internal/gateslot/reinterpret.go`, `FlagFarmEnabledEveryFarm`.** A hub whose `farm.enabled` is an environment marker that resolves to true gets no mail, and its reinterpretation marker is still written.
   - The loader expands markers through `yamlengine.Resolve`, while this function decodes the raw file. `file.Farm.Decode(&farm) != nil` then returns "nothing flagged", so the failed decode is swallowed.
   - Fix: flag a value that does not decode as a bool too.
   - Evidence: `FlagFarmEnabledEveryFarm`; `internal/yamlengine/resolve.go:22`; `applyReinterpretations` in `internal/hubreconcile/reinterpret.go` writes the marker whatever was flagged.

**Tool calls**

1. `internal/state` and `internal/lock`: whether `ReadJSON` creates the target directory ahead of the rename; the manifest did not hold it.
2. `internal/yamlengine` `SetEntries`, `Prune`, `Resolve`: how `--set` tags a bool, which paths `Prune` reports and where markers expand; not in the manifest.
3. `lymnet/peerengine/offer.go`, the `queue.Host` uses in `internal/hubview`, and `setModule` in `internal/configcli`: limits on hubs in an offer, what `connectedRow` is compared with, and whether the named unsets run; not in the manifest.

I created no throwaway repository.
