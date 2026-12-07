```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposals that the fixer carried out.

1. **LOW (F4)**: `writeFarmMachineSetup` / `machineSetupKeys`, with the script authorizing every recorded key.
   - **Summary:** a rotated or revoked key is authorized again by every later script until every hub recorded with it has paired again.
   - **Case:** hubs A and B are recorded with key K1. The operator replaces K1 because it leaked, removes it from the farm's `authorized_keys`, and re-pairs A with K2. The script holds both K2 (A) and K1 (B), so running it adds `restrict K1 lymfarm` back. Before the fix, the script held only the pairing hub's current key.
   - **Evidence:** `machine.Keys[hubPath] = publicKey` updates only the calling hub, and pruning drops only hubs whose path is gone. Neither `docs/gate-farm.md` nor the summary says that rotating a key needs every hub to pair again.

2. **LOW (F6)**: the `+installed <Provides>` branch of `lackingPackages`, against step 3 of `farmSetupScript`.
   - **Summary:** the probe now counts a provided name as held, but the setup script's own check still does not.
   - **Case:** with a virtual name in `gate.farm.packages` and a provider installed, pair says the farm holds every package. Step 3 counts only `${Package} installed` lines for the listed names, so the count falls short on every run of the script, including each run after a reboot. It then runs `apt-get update && apt-get install ... <virtual>` each time. From apt's usual behaviour, which I did not run here: a virtual name with several providers makes that install fail, and the script ends "Setup failed".
   - **Evidence:** `farmssh.go`, step 3: `[ $(dpkg-query -W -f='${Package} ${db:Status-Status}\n' {packages} ... | wc -l) -eq $(echo {packages} | wc -w) ] || (apt-get update && ...)`. The script's behaviour here predates the fix; the disagreement with pair's answer is new.

The proposals for F1, F2, F3, F5, F7, F8, F9 and F10 gave me no concrete breaking case.

Outside my lens: the `rem 5.` line in `farmSetupScript` still says "taking the hub machine's key", singular.

I made no further tool calls and created no throwaway repositories.
