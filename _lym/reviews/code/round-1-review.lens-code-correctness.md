```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff changes, I ran one concrete input through the code.

**List (function or branch, case run, verdict):**

- `nameDestination`, name `100.106.191.82-2222`: the greedy host group backtracks to the last `-`, giving host `100.106.191.82` and port `2222`, so it returns `ssh://lymfarm@100.106.191.82:2222`. Correct.
- `nameDestination`, name `farm-lan-2222` (a dash inside the host): returns host `farm-lan`, port `2222`. This is the same split `farmMachineDir` makes as `host + "-" + port`. Correct.
- `nameDestination`, name `fe80__1-2222` (IPv6, with `_` replaced): `_` falls outside the character class, so it returns `""`. Correct.
- `nameDestination`, host `my_host` (an underscore in the real host): `farmMachineDir` keeps `_`, so the name matches the IPv6 shape and returns `""`. That is a safe miss, not a wrong destination. Correct.
- `nameDestination`, trailing dash `host--2222`: returns `ssh://lymfarm@host-:2222`, which is exactly the host that was paired. A trailing dot works the same way. Correct.
- `nameDestination`, empty port `host-`, empty host `-2222`, or a non-numeric tail `host-ab`: none matches `[0-9]+$` or `+`, so each returns `""`. Correct.
- `nameDestination`, user assumption: `resolveSSHTarget` has refused any user other than `lymfarm` since 653960392 (2026-12-05). The `&lt;host&gt;-&lt;port&gt;` directory naming only arrived in 867a6a1da (2026-12-07), so every record directory was written by a pairing that logged in as `lymfarm`. The name can't carry a wrong user. Correct.
- `nameDestination`, a record first paired through an ssh config alias: `farmMachineDir` keeps the resolved `hostname` and `port`, but loses the alias's `IdentityFile` and `ProxyJump`. The destination built from the name connects with default identities and no jump host. This is the finding below.
- `pairedFarmDestination`, record with `SSH` set: `cmp.Or` takes `record.SSH`, as before. Correct.
- `pairedFarmDestination`, `SSH` empty, IPv4 name, a hub that exists: counted; one destination is returned. This is the new behaviour the goal asks for. Correct.
- `pairedFarmDestination`, `SSH` empty, IPv6 name: `""`, so it is skipped and the zero-record refusal follows, the same as before. Correct.
- `pairedFarmDestination`, `SSH` empty, a name that can be read, every hub gone: `listsExistingHub` is false, so it is skipped. Correct.
- `pairedFarmDestination`, record that can't be read: the `unreadable` branch is untouched. Correct.
- `pairedFarmDestination`, an older record that still lists an existing hub, beside a newer record of another machine: both count now, so the call refuses with "2 farm machines are paired" and names both destinations. Before the diff the older record was ignored. This is a real dual pairing and the way forward is named, so it is correct.
- Refusal texts in the zero case: they are reached only when no record names a destination, by either source. Still true. Correct.
- `joinFarmInBackground`: it calls `pairedFarmDestination`, so a background pairing is now due for older records with a host that can be read. That is consistent with the goal. It also carries the alias risk below, without the operator in the loop.
- Test, `writeOlderRecord` with the `hubs` TempDir: the hub exists, so the IPv4 case expects a destination and the IPv6 case expects a refusal. Both run the cases they say they run. Correct.

**Findings:**

1. **LOW, design.** Location: `internal/gatecli/farmmachine.go:152` (`nameDestination`), reached from `pairedFarmDestination:181` and the automatic `joinFarmInBackground` (`internal/gatecli/farmssh.go:725`).
   - **What goes wrong:** for an older record whose pairing used an ssh config alias, the destination built from the name skips the alias's `IdentityFile` and `ProxyJump`. The pairing that follows can then resolve to a different key or an unreachable route. `writeFarmMachineSetup` (`farmmachine.go:120`, called at `pair.go:288` before the probe at `pair.go:292`) still replaces the record's `Key` and rewrites the shared setup script with that key.
   - **Evidence:** `farmMachineDir` (`farmmachine.go:52-55`) keeps only `target.host` and `target.port`. `resolveSSHTarget` / `parseSSHConfig` (`farmssh.go:98-136`) take the identity files from `ssh -G` of the destination given.
   - **Why only LOW:** the probe output then tells the operator that the farm doesn't trust the key. It only bites records first paired through an alias.

No throwaway repositories were created.

Tool calls:
1. `git log -S` on the record's `ssh` field, the farm-user check and `farmMachineDirChars`, to date when the user refusal and the directory naming arrived. My context had the code but not its history, and the date order settles the focus question on the hard-coded farm user.
