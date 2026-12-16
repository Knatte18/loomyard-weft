```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that the ways forward the fix introduced can be carried out and lead somewhere.

1. **MEDIUM: D11 "The first run also records the SSH port … 2222 on a farm-user machine and 22 on any other, or the port `--ssh-port` gives"**
   - **Summary:** the WSL first run either records the wrong port or loses the flag.
   - **Evidence:**
     - On a fresh WSL distribution there is no farm user yet, so the machine is "any other" and gets 22. The record then keeps 22 ("unless the peer record names one"), so the rerun from the Windows script never moves it to 2222.
     - If the exception means the first run records nothing, a `--ssh-port` given there is lost, because D9's last step reruns `lym peer start` with no flag. The Windows script printed by that first run also has to proxy some port.
     - The text does not say which reading holds, nor which port that script carries.

2. **MEDIUM: D13 "it refuses and names `--offer` with a fresh token from the other machine as the way forward", and D12 "the token flow is the way past it"**
   - **Summary:** a token from a farm-user machine carries no destination unless the operator passes `--ssh`.
   - **Evidence:**
     - `internal/peercli/cli.go` passes the `--ssh` flag alone, default empty. `MakeOffer` puts `request.SSH` in the token as it is (`internal/peerengine/offer.go`).
     - `Approve` then sets `peer.SSH = offer.SSH`. The hub would approve the farm with no destination and could not log in to it.
     - Discovery's fill-in of the dialled address does not cover a token. The record should name `--ssh` in the way forward, or have `lym peer offer` use D11's port and the machine's address, with the operator naming the host on WSL.

3. **MEDIUM: D8 "the verb names the root step", and D9 "A `lym` whose setup needs a later revision names the root step and its command"**
   - **Summary:** the named peer setup script may be missing or stale.
   - **Evidence:**
     - Per the changed D9 and criterion, approve, revoke, keep-off and serve no longer write the script. D11 is the only place that says it is written.
     - A machine on the token flow (D17) that never ran `lym peer start` has no script at the named path. A machine with a newly installed `lym` still holds the older revision's script, so running it never reaches the needed revision.
     - The way forward should name `lym peer start` first, or the naming verb should write the current script.

4. **LOW: D10 "the task retries that read until the host has one"**
   - **Summary:** the retry never ends on a Windows host that is on no tailnet.
   - **Evidence:** D17 supports such farms, through SSH or the token flow, and the same script registers the same logon task there. The text gives no end for a host without `tailscale`.

I found no problem in these:
- The keyless-policy refusal names `lym peer start`, and the peer record holds every peer's key, so the rewrite succeeds.
- D15 names `lym peer start` as the lack, and that verb runs under a strand.
- The parked ports are freed by the root step that empties `authorized_keys`.
- `lym peer serve on --own-user` is reachable before the WSL first run.

Tool calls:
- Read `internal/peercli/verbs.go` (matching lines) and the offer command in `cli.go`: my context showed `MakeOffer`, but not whether the verb falls back to the recorded destination.
