```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens, checking the record's decisions against each other.

**Pairs checked**
- D1 × D2, role edits against each half's check: held.
- D1 × D7, `--farm-for none` or `leave` against the stop of the farm server: `leave` held as stated, dropping the half broken with D8 (finding 1).
- D1 × D8, bindings dropped by block or forget: held for the bindings; the emptied list is finding 1.
- D1 × D11, names bound to the keys of the first round: held.
- D1 × D15, first join with no flags, and `leave` with no second derivation since no peers remain: held.
- D3 × D4, evicted key against recorded key: held, since the far side answers an unproven caller with no proof, so its key stays replaceable.
- D3 × D5, rename against the key line, and changed key against a new join: held.
- D3 × D8, forget or block against learning anew, and node id against a second name: held.
- D3 × D10, trust follows the proven key: held.
- D3 × D15, derived role learns no peer, approved keys count at once: held.
- D4 × D8, block notice behind the proxy: held.
- D4 × D11, release key and per-asker key from a WSL peer: held.
- D4 × D15, WSL farm without the feed keeps known peers: held.
- D5 × D8, key line removed, new SSH join needed: held.
- D5 × D15, admit restarts today's service, SSH-only pair: held.
- D6 × D7, relayed runs against a service restart: held.
- D6 × D8, link closed while the farm connection stays: held while the server lives; see finding 1.
- D6 × D15, stored pairings and the old listener port: held.
- D7 × D7, kept copy against two installs in a row: broken (finding 2).
- D7 × D8, farm half dropped against a granted run: broken (finding 1).
- D7 × D9, own entry in the policy against the pool: held. Today's `Pool` counts that entry as one extra slot, only until the new build serves.
- D7 × D11, new pin against the login's key: held.
- D7 × D13, start through the unit and restart inside its cgroup: held.
- D7 × D14, `lym peer start` lifts the refusal: held.
- D7 × D15, first upgrade, policy keys, hand-installed `lym`: held.
- D8 × D15, last peer forgotten: machine stays joined, held.
- D9 × D15, pool as the sum of caps: held.
- D10 × D15, approved peers keep trust: held.
- D12 × D15, hub enabled after the derived read: held.
- D13 × D14, way forward of the refusals: held.
- Constraint on source addresses × D7: broken in wording (finding 3).
- The other constraints × D4, D6, D7, D13: held.
- Acceptance criteria × their decisions: held, but the D7 and D8 bullets cover neither finding 1 nor finding 2.
- Added entry (parent) × Open risks: broken (finding 4).

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md:292`
   - Summary: Blocking the last machine `--farm-for` names drops the farm half. D7 then stops the farm server with no wait, which cuts the granted run D8 says finishes.
   - Path: the farm has `--farm-for S`, S has an active run, and the operator runs `lym peer block S`. D8 (line 290) promises that the run "finishes over its open farm connection". Line 292 drops the farm half, and D7 (line 219) says "It stops the server when the role drops that half." D7's rule against stopping a server with active runs covers a release only (line 241). `--farm-for none` meets the same stop.
   - Evidence: `lymnet/farmserve/serve.go`, `serveStored`: the server's end ends its context and every dial loop with its runs. `docs/gate-farm.md`, "Peers": ending the running farm server "ends its runs".
   - Fix: in D7, say the server takes no new lease once the half drops and stops when its active runs have ended. Say whether `lym peer leave` waits too.

2. MEDIUM, design, `_lym/discussion/decision-record.md:247`
   - Summary: The kept copy is the release the operator's side last replaced, not the one that last served as the farm user, so a swap back can install a release that never served there.
   - Path: the farm server serves R1 and waits for active runs. R2 installs on the operator's side, so the copy is R1. R3 installs before the server took R2, so the copy is R2, since R2 was never refused. The server then dies, R3 goes in through the login and fails, and the swap back sends R2. D7 (line 245) promises "the release that served before". If R2 fails too, nothing older is left, since line 254 puts in "none but the kept copy".
   - Evidence: `lymnet/lymrelease/install.go`, `storeRelease`, replaces the release directory at every install, whatever the farm server runs. `lymnet/farmlisten/deploy.go`, `checkDeploy` and `keepServed`: today's sender keeps a release only once the farm reported running it.
   - Fix: replace the kept copy only with a release the farm user's server has reported running.

3. LOW, consistency, `_lym/discussion/decision-record.md:490`
   - Summary: The constraint says no rule in a WSL distribution "may rest on a source address", while D7 (line 223) limits the farm user's key line to loopback addresses on machines that include WSL farms.
   - Evidence: D7's limit works there, because proxied connections arrive from the Windows host's address (`docs/gate-farm.md`, the paragraph on `from=` under "Peers"), so only the constraint's wording is too wide.
   - Fix: narrow it to: no rule there may tell one remote machine from another by its source address.

4. LOW, consistency, `_lym/discussion/decision-record.md:519`
   - Summary: The second Open risks bullet still asks whether `machine-start-fa-followup-a9db22` should run. The parent's added entry (line 473) answers that and orders the bullet removed.
   - Fix: delete lines 519 to 522, and mark the matching line in the support log's Question ledger as answered.

Tool calls: none. No throwaway repository was created.
