```yaml
lens: fix-way-forward
outcome: reported
```

Task: check the ways forward the fix introduced (lens fix-way-forward).

**1. MEDIUM: D15, "The first deploy of the new build and `lym peer join` therefore restart a peer service that has recorded no build (D7)."**
- Summary: for a pair joined over SSH alone, the step D15 names leaves the far machine's peer service on today's build.
- Evidence:
  - D15 says the operator "installs the new `lym` on both machines and runs `lym peer join --ssh` once". That join runs on one machine, and the far machine runs only `lym peer admit <machine>` (D5).
  - The changed text gives the restart to the deploy and to `lym peer join`, not to `admit`.
  - Today's service restarts only on `peerservice.ErrInstalled` (`lymnet/farmserve/peerservice.go:356`), so a hand-installed `lym` never restarts it.
  - The far service then knows no key proof, and `lym peer list` keeps naming a step the operator has already done.
- `lym peer admit` needs the same restart, or the same way forward when the service runs outside its unit.

**2. MEDIUM: D3, "A new key under a known name is never taken by itself … `lym peer forget <machine>` (D8) as the way forward", with D8 and D1.**
- Summary: the record does not say that a machine keeps its own key for a peer it forgets, blocks or leaves. If that key is made anew, coming back is refused on the other machine.
- Evidence:
  - Suppose A runs `block B` and then `block B --remove`, or `leave` and then `join`. B still records A's old key.
  - If A presents a new key, B refuses it under the new D3 rule until someone also runs `forget A` on B. After a `leave` that means every peer.
  - D8 still says that after `--remove` "the machine is then learned anew", with no step on the other machine.
  - Today's `Revoke` (`lymnet/peerengine/record.go:517`) leaves the key files in place, but the record does not carry that over.
- D8 should say that these verbs keep this machine's own key for the peer, or name the `forget` needed on the other side.

**3. MEDIUM: D4, "Past the cap the oldest key made for a machine that is not linked goes. That machine then learns a new one at its next dial."**
- Summary: the promised recovery fails for a machine that has already recorded the key.
- Evidence:
  - D3 lets an answer replace a key only until "a connection has proved it".
  - "Not linked" can be read to include a recorded peer that is offline, or one this machine has forgotten or blocked. That peer holds the key as recorded, so its next dial refuses the new one.
  - Today's cap removes only marked keys, and an approval clears the mark (`unmarkKey` in `lymnet/peerengine/pending.go`).
- The text should limit eviction to keys no connection has ever proved.

**4. LOW: D7, first-upgrade bullet, "`lym peer list` names the failed release and the server's log, with two ways forward: mend the cause on that machine …".**
- Summary: the operator cannot read the named log as their own user, so the first way forward starts at a file they cannot open.
- Evidence:
  - `startEntryServer` writes the log under the install directory with mode 0600, in a directory "which only the farm user may enter" (`lymnet/farmserve/entry.go:182-190`).
  - The Windows script makes the install directory with mode 0700.
- The bullet should have the login return the cause, or say that reading the log takes root.

**5. LOW: D3's way forward `lym peer forget <machine>` on a machine with the role D15 derives.**
- Summary: on a machine that has not yet run `lym peer join`, `forget` alone does not bring the reinstalled peer back.
- Evidence: D15 says such a machine "learns no new peer by itself until the operator runs `lym peer join`". There the way forward must name the join too.

I found no fault in the other new steps:
- the unset that names its layer (D12)
- the swap refusals (D13)
- the peer setup script for the farm user (D15)
- ending the service and running `lym machine start` (D15)
- the later `--farm-for` join on a send-only WSL machine (D4)
- the added acceptance rows

I made no further tool calls and created no throwaway repository.
