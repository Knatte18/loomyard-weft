```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the record's claims and bounds through the bound-breaker lens.

**Findings**

1. **BLOCKING — D3 and D4: the upgrade path stops the farm running today.**
   - D3 promises that an existing paired farm carries over "with no re-pairing". D4 says a server takes a lease "only for an accepted hub" with a per-peer cap, and that on a farm-user machine the acceptance facts reach the server only through the setup script.
   - Counterexample: Neve deploys and the release reaches Septim over `farmwire` (D9). Septim's server holds pairings that carry no acceptance facts and no cap, so it refuses every lease from Neve's hubs until the operator reruns the root setup script.
   - If instead a missing fact defaults to the cap of 1 from D4 and the auto-mode assumptions, today's multi-slot farm drops to one slot.
   - D1's per-peer key is also missing for a carried-over pairing, because today's key is "the first public key ssh offers". The first `approve` after the upgrade makes a new key that Septim does not authorize.
   - Evidence: D3, D4, D1, and the farm agent's report on pairing keys.

2. **BLOCKING — D1 and D4: `revoke`, `serve off` and cap changes cannot reach a farm-user server.**
   - On a farm-user machine the server runs as `lymfarm` and reads its own install dir, which only that user can read. The key line sits in `lymfarm`'s `authorized_keys`, which the root setup script writes.
   - `lym peer revoke` and `serve off` write the operator's D1 record. So the revoked peer keeps its SSH login as the farm user, and with it the start script that `PATTERN-lym-release` says can "replace the server as the farm user".
   - That breaks D1's bound that revoke "removes the authorization D5 installed", and D4's bound that `serve off` stops new leases.
   - Evidence: D4's sentence on the setup script, and the agent report that farmserve pairings are "readable by the owner only".

3. **BLOCKING — D7: keep-off makes some tiers fail permanently.**
   - Under keep-off, a run no peer can take fails with no local fallback. But `RunBar` in `internal/farmcore/placement.go` keeps some tiers off any farm for good: `BarResultsFile`, `BarResultsInvocations`, the memory-cap bar, and `BarKeptOffFarm` from `gate.tiers.<t>.farm: false`.
   - Counterexample: OSL46 keeps off `go`, and the hub has a tier with a results-file counter or `farm: false`. That tier fails on every gate call, and no peer connection can fix it.
   - The record never says how keep-off meets these bars.

4. **MEDIUM — D2: "a token whose release pin key differs from this machine's pin is refused" has no meaning on Neve.**
   - Neve is the signer and holds a key with no pin. `lymrelease` says "with a key and no pin, a machine trusts its own public key".
   - A machine that holds neither a key nor a pin is "not linked", and the record does not say whether such a machine can offer or approve.
   - The check should compare the key each machine trusts and state the case of a machine with neither.

5. **MEDIUM — D6 bound: "held off by D10's verified-release rule" points at the docs decision.** The release rule is D9. In own-user mode, the record also never says where the server's binary swap installs.
   - On OSL46 the own-user server, running as the operator, and the hub's listener, which takes the releases a farm offers, can both install the same release into the operator's one `lym`.
   - That is two `lymrelease` installs on one target, and their concurrency is not bounded.

6. **MEDIUM — D5: the runner-dials relay has no liveness or hub-choice mechanism.**
   - The hub's listener starts on demand from a gate call, and today the sender starts the farm's server over SSH. In runner-dials mode the sender can do neither.
   - When OSL46's session dials in while no listener runs, `lym peer link` has nothing to relay to. The record names no listener start and no redial cadence (`PATTERN-daemon-wakeups`).
   - One forced command per key has to pick among several hubs. The pick can only come from `SSH_ORIGINAL_COMMAND`, which the peer controls, and the record does not state it is checked against the allow-list.

7. **MEDIUM — D4 presents "hubs by origin repository" as a bound, but the sender asserts it.**
   - An approved peer can name any accepted origin and run any tests under it, because the run is arbitrary code. The hub list is policy, not a security bound.
   - Load is also not bounded on a machine that both serves and runs its own hubs, such as Neve. Its local gateslot pool and the served slots are counted separately.

8. **LOW — D2: the mail address is undefined.** "That machine's prime orch": machine mail needs `<machine>::<hub>:<role>`, and the sender does not know the other machine's hub shortnames.

9. **LOW — D7: trying peers in turn adds up the wait.** Each attempt waits out the dial bound before the next one, so with N peers the wait reaches N times the bound before the local or failed result.

10. **LOW — `## PATTERN changes`: the new text drops "settings" from what travels.** Run settings travel today ("beside run settings"), so the existing code would break the rule as worded.

11. **LOW — D3: a renamed peer silently turns routing off.** `gate.farm.peers` holds machine names, but `lym machine name` can rename a machine. The list then names an unknown peer and that route stops with no warning.

**Claims attacked**

- D1 "grants nothing until the other side approves": held for the run path; broken for revoke (finding 2).
- D1 "revoke ends the link on the next lease": broken on farm-user machines (finding 2).
- D2 "token holds only public data": held. "Pin differs → refused": broken (finding 4).
- D3 "no re-pairing": broken (finding 1). "Peer outside list never receives code": held. "Skips own name": held, since self is never approved; rename is finding 11.
- D4 caps and `serve off`: broken on farm-user machines (finding 2). Hub acceptance as a bound: weak (finding 7).
- D5 "forced command reaches only an allowed hub's listener": unbounded hub choice and no liveness (finding 6).
- D6 "never falls back untented": held as stated. "Held off by verified release": wrong reference and install race (finding 5).
- D7 "keep-off moves a run only to an allowed peer": held. "Fails naming the way forward": broken for barred tiers (finding 3).
- D8 masking and readable status: held, with the lymdirs naming across users unclear (minor).
- D9 "other build takes no runs": held (existing `TestACallerOfAnotherBuildIsGrantedNoRun`).
- Constraint "PATTERN-lym-release unchanged": held except for the own-user install target (finding 5).

**Tool calls**

- Grepped `internal/farmserve/pairings.go` for record fields and `internal/farmcore/placement.go` for the bar reasons. My context held only the subagent's summary of those bars, not their list; the grep found no json tags in pairings.go.
