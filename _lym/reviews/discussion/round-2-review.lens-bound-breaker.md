```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens on round 2. I attacked every bound, guard, guarantee and claim about existing code in `decision-record.md`.

## Claims attacked

**D1**
- No machine gains by claiming a name: **broken** (B3).
- Join refuses with no terminal or under a strand: held.

**D2**
- F checks its half at every lease: held.

**D3**
- Address vouches for the node, the key vouches for the peer: held.
- "Neither can take a known peer's entry", through the nonce signature: **broken** by relaying (B1).
- "Every later connection proves the recorded key": **broken** by D15's proofless link (B2).
- A replaced key drops what was bound to it: held.
- Rename only over a proven connection: held, if the entry's own `KeyFile` is used and not a key made for the new name.
- Cap of 64 peers: held. One listed node can fill it, which shuts out a new machine and grants nothing.

**D4**
- A caller through the proxy gets only public facts: held as a secrecy bound. It contradicts D15 for an older peer (B2).
- Evicting an unproven key costs one more dial: held under a flood of names.
- The feed runs before the join and after every logon: held.

**D5**
- `restrict` gives no shell or forwarding, and `peer admit` has a stated guard: held.

**D6**
- Every byte travels inside Tailscale or SSH: held against an outsider, but a relaying process on a listed node sees it all (B1).
- A fallen-back server keeps its stored pairings: held.

**D7**
- Today's `KeyLines` and `RunEntry` admit an entry with no hub: held. Today's `Pool` counts that entry as one more slot (B8).
- Today's server falls back by itself: held (`swap` renames its own binary, `restorePrevious` puts it back).
- `release-install` runs no `lym`: **broken** at the login step (B6).
- The deploy or the install keeps the earlier release: **broken** after an unsigned deploy or an interrupted install (B7).
- A server with active runs is never stopped for a release: **broken** by a race (B9).
- The loopback limit on the key line: held.

**D8**
- A run granted before a block finishes: **broken** when the last named machine is blocked (B5).
- A block by node id behind the proxy: held, through the dial back.

**D9**
- Pool bound: held.

**D10**
- An unnamed link gets no trust: held for the stamp. The operator's mail to that name still goes to whoever holds it (B3).

**D11**
- A key is pinned only by the operator's yes: held.

**D12**
- The keys are unread and no code leaves without `--send`: held.

**D13**
- The cgroup limit and the check before the unit starts: held. Hibernation is stated as an assumption.

**D15**
- Older builds ignore added fields: held (`json.Unmarshal`).
- Today's peer service restarts only after its own discovery installed a release: held as a fact.
- The three named restarts cover every case: **broken** (B4).
- A derived role is written once at the first read: weak (B10).

**D14, D16, Constraints**: no break found.

## Findings

**B1. BLOCKING, design, `_lym/discussion/decision-record.md:97` (Bound at 116-119)**
- **Summary:** the key proof can be relayed, so a process on a listed node can sit inside a known peer's proven connection.
- **Counterexample:**
  1. M runs on a listed node. It dials A as "B", and dials B as "A". A WSL B accepts any caller; another B accepts M's listed address.
  2. M passes each side's nonce to the other and returns the real signatures. Both sides accept.
  3. The frame keys come only from a public token and the two challenges, which M knows for both connections. M can then read and forge every frame.
- **Reach:** hub farm tokens (D6), hub code, false passes, and mail that `--trust-orch` stamps trusted. This contradicts the Bound and D10.
- **Evidence:** `lymnet/farmwire/proof.go` `SessionKeys` and `Proof` (HMAC over token and challenges, no key exchange); `lymnet/peerservice/exchange.go` `discoveryToken`, commented as public; `lymnet/peerservice/discovery.go` `admits`.
- **Fix direction:** each side signs a fresh ephemeral key exchange together with both names, both recorded keys and its role. The connection's frame keys derive from that exchange, and the farm connections use the same rule.

**B2. MEDIUM, design, `_lym/discussion/decision-record.md:425`**
- **Summary:** D15's link for a peer without key proof is a downgrade path that D3 and D4 rule out.
- **Counterexample 1:** a process on a listed node, or any caller at a WSL port, gives a known peer's name and public key and omits the proof fields. It gets that peer's link. One link per peer is allowed, so it can displace or block the proven one and stop gate runs and mail.
- **Counterexample 2:** a WSL machine updated first is dialled by an older peer that cannot prove a key. D4 tells it only name and keys, so D15's release link never forms there.
- **Evidence:** `lymnet/peerservice/link.go` `link` (admits on name and public key, and closes the held link).
- **Fix direction:** accept a proofless link only from a peer that has never proved its key, never in place of a proven link, and name it as an exception in D3 and D4.

**B3. MEDIUM, design, `_lym/discussion/decision-record.md:51`**
- **Summary:** "no other machine gains by claiming the name" fails when the claimant answers first.
- **Counterexample:** OSL46 is offline. A process on a listed node answers the join's round as "osl46". The operator runs `--trust-orch osl46`, which binds to the impostor's key. Its mail is then stamped trusted, although Open risks says such a machine cannot instruct an agent.
- **Also:** with no flag at all, letters addressed to `osl46::…` go to the impostor. Open risks does not list that.
- **Evidence:** `internal/creelcli/peermail.go` `Outbound` (selects letters by machine name alone).
- **Fix direction:** the join shows each named machine's node and key, and refuses a name that two answers claim. D1 and Open risks state what remains.

**B4. BLOCKING, design, `_lym/discussion/decision-record.md:430`**
- **Summary:** a running system installs the new build by two paths that D15 does not cover, and they leave today's peer service running for good.
- **Counterexample:**
  1. A sender's farm listener installs a release its farm offers, or an own-user farm server installs one a caller pushes. Neither is the peer service, a deploy or a hand install.
  2. The listener or server restarts as the new build, which needs a new peer service for every farm connection (D6).
  3. Today's peer service is pushed the same release and decides `DecisionCurrent`. It never signals an install, so it does not restart.
  4. Gate runs stop until the operator acts or the machine reboots. This breaks D15's title and "gate runs start again".
- **Evidence:** `lymnet/farmlisten/release.go:251`, `lymnet/farmserve/ownrelease.go:96`, `lymnet/peerservice/release.go` `receiveRelease`, `lymnet/lymrelease/decide.go`.
- **Fix direction:** any listener, farm server or gate call of the new build that finds a peer service with no recorded build restarts it, under the same unit rule as the deploy.

**B5. MEDIUM, design, `_lym/discussion/decision-record.md:290`**
- **Summary:** blocking the last machine that `--farm-for` names cuts its granted run, which D8 promises will finish.
- **Counterexample:** F runs `--farm-for S` and holds an active run of S. `lym peer block S` drops the farm half (line 292). D7 line 219 then stops the server, and the run dies.
- **Fix direction:** D7 stops the server for a dropped half only once no run is active.

**B6. MEDIUM, design, `_lym/discussion/decision-record.md:240`**
- **Summary:** the swap back depends on the failed `lym`. The login script runs none, but sshd gets the key from `lym farm keys`, run by the farm user's installed `lym`.
- **Counterexample:** the failed release's keys mode breaks, or refuses the policy. Every loopback login is then refused, so the kept copy cannot be put back.
- **Evidence:** `lymnet/peerengine/setup.go` `keysWrapperScript`; `lymnet/peerengine/policy.go` `KeyLines`.
- **Fix direction:** state this case, with the peer setup script run from a working `lym` as the way forward.

**B7. LOW, design, `_lym/discussion/decision-record.md:247`**
- **Summary:** the kept copy can be missing or mixed.
- **Counterexample 1:** a deploy whose release gate fails still replaces `lym` and signs nothing. At the next signed deploy, the release directory and the installed `lym` no longer match.
- **Counterexample 2:** an install that dies between storing the release and renaming `lym` is run again. It then finds the new manifest beside the old `lym`.
- **Evidence:** `lymnet/lymrelease/install.go` `installParts` (stores before the rename); `docs/gate-farm.md`, "when it fails, `lym` stays installed and no release is written".
- **Fix direction:** keep a copy before any replacement of `lym`, and only when `lym` hashes to the manifest's value. Otherwise the earlier copy stays.

**B8. LOW, consistency, `_lym/discussion/decision-record.md:225`**
- **Summary:** the machine's own policy entry adds one slot to the pool of a server of today's build, against D15's "Its pool is the sum of its caps".
- **Evidence:** `lymnet/peerengine/policy.go` `Pool` (`max(peer.Slots, 1)` for every entry).
- **Fix direction:** state the extra slot as the cost until the new build serves.

**B9. LOW, design, `_lym/discussion/decision-record.md:239`**
- **Summary:** a run can be granted between the check that no run is held and the login, which sends the server SIGTERM.
- **Evidence:** `lymnet/peerengine/setup.go` `serverLockLines`.
- **Fix direction:** the peer service relays no new lease from the check until the install ends.

**B10. LOW, design, `_lym/discussion/decision-record.md:413`**
- **Summary:** one moment decides the send half for good. A hub whose prime or config does not read at that first read is left out, so a working sender is written as one that does not send.
- **Evidence:** `internal/peercli/link.go` `liveHubs` (logs and skips such a hub).
- **Fix direction:** write the derived role only when every live hub read.

## Tool calls

1. Read `lymnet/farmwire/proof.go` and grepped `conn.go`: the context lacked how frame keys are derived, which B1 rests on.
2. Grepped the callers of `lymrelease.Install` and read part of `lymnet/farmserve/ownrelease.go`: the context lacked the install paths outside the peer service, which B4 rests on.

I created no throwaway repository.
