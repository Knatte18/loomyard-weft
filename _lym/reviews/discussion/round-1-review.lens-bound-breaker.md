```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens on the decision record (round 1). I attacked every bound, guarantee and claim about existing code.

**Claims attacked**

Held:
- D1 leave: neither a boot nor `lym machine start` brings the services back.
- D5: `restrict` plus the forced command gives no shell, terminal or forwarding.
- D7: today's `lym farm keys` renders a hub-less peer entry as a login with no port (`KeyLines`, lymnet/peerengine/policy.go:126-152).
- D7: `release-install` runs no `lym` (login.go:61-131).
- D8: a granted run finishes over its own connection.
- D11: the background never pins a release key.
- D12: an older build keeps the four retired keys.
- D15: an older build ignores added fields in today's frames, since they are decoded with plain `json.Unmarshal`.
- D15: a peer approved with no hubs stays unserved.

Broken:
- D3: only someone who can add an untagged node can join. (F1)
- D1: a bound name cannot be gained by claiming it. (F1)
- D4: the distribution records nothing about an unknown caller. (F3)
- D5 and D1: a join needs a terminal and no strand. (F4)
- D7: when the release fails, the one that served before is put back. (F5)
- D7: the release share works "as today", and the fallback fires only when no server serves. (F6)
- D7: an entry with no hub is given no lease. (F9)
- D13: a run's files stay off the disk. (F7)
- D13: the in-unit probe is enough. (F8)
- D15: gate runs start again once both machines run the new build. (F2)
- D12: `lym config gate --unset <key>` is the way forward. (F10)

**Findings**

**F1. BLOCKING, design, D3 (also D1 and Open risks)**
- **Summary:** The stated bound is wrong, because a tailnet address proves a node, not the operator's user or the peer service on it.
- **Counterexample:** Another local account, or a container whose traffic leaves NATed through the node's address, dials port 42099 on Septim from Neve. It says it is `neve` and offers a new key.
  - The node id matches, so D3 takes the key. The impostor gets Neve's sender place without adding any node.
  - If it gives a new name instead, "a known node with a new name keeps its entry", and what `--farm-for` and `--trust-orch` bound follows it. That includes trusted orch mail.
  - A second WSL distribution on one Windows host dials from the same node address, so it renames the first one's entry.
- **Fix:** Take a new name only with proof of the recorded key. Refuse a new key under a known entry until `lym peer forget`, or drop the `--trust-orch` and `--farm-for` bindings with it. State the remaining bound: any process that can send from a listed node.
- **Evidence:** lymnet/tailnet/status.go:139-148 (`Admits` checks the address only); lymnet/peerservice/discovery.go:319-325; decision-record.md:91-102 and 48.

**F2. BLOCKING, design, D15 and D7**
- **Summary:** The machine that signs releases never restarts its peer service on the new build, so gate runs from Neve do not resume.
- **Counterexample:** A production deploy on Neve replaces `lym` and restarts only the farm listeners.
  - The peer service re-executes only after its own discovery installed a release. A machine that trusts its own key never does that.
  - The old process still pushes the release, since it reads it from disk. Septim updates, but Neve's peer service has no key proof, so D15 gives that link releases alone.
  - Runs from Neve stop until someone restarts the service by hand. This fails the first live-trial bullet, "before any join … a gate call from Neve runs there".
- **Fix:** Have the deploy, or the peer service itself, restart the service when the installed `lym` changes by any route. Say what moves the first upgrade, because the service then running is today's build.
- **Evidence:** tools/deploy/release.go:252-264 (listeners only; a search of `tools/` for the peer service finds nothing); lymnet/farmserve/peerservice.go:351-358; lymnet/lymrelease/decide.go:66-68 (`trust.Own` installs none); lymnet/peerservice/release.go:28-57.

**F3. MEDIUM, design, D4**
- **Summary:** "Records nothing about such a caller" contradicts giving that caller this machine's key for it.
- **Counterexample:** Keys are per peer (D3: "its key for that peer"). To answer an unknown caller, the distribution must make a key under the name the caller claims, and keep it, or the caller has learned a key nobody holds.
  - Today `DiscoveryKey` writes the key file and a mark, and past the cap deletes the oldest marked key with no pending offer.
  - With no pending offers left, a caller cycling through names evicts the key a real, not yet linked peer has just learned.
- **Fix:** Use one key per machine, or state that the key is made and kept, with its cap and what eviction does.
- **Evidence:** lymnet/peerengine/pending.go:151-182 and 211-226; lymnet/peerservice/exchange.go:97.

**F4. MEDIUM, design, D5 with D1 and D11**
- **Summary:** The far half of `--ssh` is a new entry point with no stated guard.
- **Counterexample:** Step 3 has the logged-in machine write a key line, record a peer and, by D11, pin a release key. That is some `lym` command there, run with no yes on that machine.
  - An agent under a strand on that machine can run the same command directly, with a name and key of its own. That skips the terminal, the strand refusal and the shell guard's row.
  - D5's bound covers only an agent that holds the SSH login.
- **Fix:** Name the far-side command, have it refuse under a strand and outside an SSH login, and add it to the guard's row.
- **Evidence:** decision-record.md:51, 131-137 and 245; internal/shellguard/rows.go:418-419 (the row matches named verbs only); internal/peercli/link.go:118-126 (today's forced command checks for a login).

**F5. MEDIUM, design, D7**
- **Summary:** The peer service has no stated copy of "the release that served before" to put back, and nothing stops the failed one being taken again.
- **Counterexample:** `Install` overwrites the release directory and renames the new `lym` over the old. The farm user's previous copy is not readable by the operator, and `release-install` takes only a payload.
  - On the first upgrade today's build does the install, so it keeps no copy either. Today the sender keeps one, and D7 removes the sender's deploy.
  - After a swap back, the share still holds the newer release. The old server takes it again if it passes its own probe, and the cycle repeats. Today's "no release up to the failed one again" record belongs to the sender's deploy.
- **Fix:** Say where the kept copy comes from, the first upgrade included. Add a failed-serial record that also stops the share.
- **Evidence:** lymnet/lymrelease/install.go:121-135 and 236-252; lymnet/peerengine/login.go:124-128; lymnet/farmlisten/deploy.go:177-196 and 618-624; lymnet/farmserve/sharedrelease.go:131-160.

**F6. MEDIUM, design, D7**
- **Summary:** The fallback can kill a healthy farm server in the middle of its runs.
- **Counterexample:** A farm user's server that takes a shared release waits, with no time limit, for its active runs to end. If a run outlasts D7's bound, no server yet serves the new release, so the peer service uses `release-install`. The login then sends SIGTERM to the running server, which cuts its runs.
- **Fix:** Start the bound only once the server holds no run, or when no server answers at all.
- **Evidence:** lymnet/farmserve/update.go:354-364; lymnet/peerengine/setup.go:244-262; login.go:113.

**F7. LOW, design, D13**
- **Summary:** "Keeps a run's files off the disk" does not hold when a laptop hibernates.
- **Counterexample:** Hibernation writes memory to the swap area whatever `MemorySwapMax` says. Before this change a machine with swap on was refused, so the case is new. The Windows script turns hibernation off for this reason.
- **Fix:** State it as a bound, or have the probe or `lym peer list` name it.
- **Evidence:** lymnet/peerengine/windowssetup.go:134-136; decision-record.md:272-284. The hibernation behaviour is general kernel knowledge; I did not test it.

**F8. LOW, design, D13**
- **Summary:** A swap refusal inside the unit is invisible.
- **Counterexample:** On a user manager without the memory controller, the probe before the start defers swap to the unit. The server in the unit then finds no limit and exits with the machine-probe status, which the unit never restarts. `systemctl start` has already returned, so the start reports success. The Constraints name the controller need, but no Decision says who reports its lack.
- **Fix:** Have the start check the delegated controller, or wait for the server to serve.
- **Evidence:** lymnet/farmserve/unitstarts.go:67-68 and 101-104; units.go:96-101 and 168-173.

**F9. LOW, consistency, D7 with D1 and D2**
- **Summary:** "An entry with no hub is given no lease" clashes with `--farm-for`, which names machines and no hubs.
- **Counterexample:** A sender linked under `--farm-for all` has no accepted hubs in the record, the same shape as the farm's own key entry. Either that sender is refused or the login entry is admitted.
- **Fix:** Say what a policy entry holds for a role-admitted sender, and tell the own-login entry apart by something other than having no hubs.
- **Evidence:** lymnet/farmcore/peers.go:203-220 (`AdmitOriginUnaccepted`); lymnet/peerengine/policy.go:43-52.

**F10. LOW, consistency, D12**
- **Summary:** The named way forward misses the file that usually holds the keys.
- **Counterexample:** `gate.farm.ssh` and `gate.farm.listen` are written to the machine layer. The retired-slots warning needs `--layer machine --unset` from the prime. `lym config gate --unset <key>` without a layer targets another file, so the warning stays.
- **Fix:** Name the layer in the warning.
- **Evidence:** internal/gateslot/config.go:348-354 and the `retiredFarmSlots` warning at 428-460.

**Tool calls**
1. lymnet/peerengine/pending.go and lymnet/lymrelease/share.go: only their signatures were in context, and F3 and F5 rest on them.
2. A search of `tools/`, `cmd/` and `internal/machinecli` for the peer service: context did not show what restarts it after a deploy.
3. `updater.await` in lymnet/farmserve/update.go, with a search of `internal/configengine`: context lacked the wait for active runs.
4. tools/deploy, `ValidateMachine` and the retired-slots warning: confirms F2 and F10.

I created no throwaway repository.
