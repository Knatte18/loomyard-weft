```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens review of the decision record and support log. I attacked each claim, bound and guarantee in them.

**BLOCKING — D8: the keys command can admit keys for accounts other than the farm user.**
The bound says the farm user's `lym` "decides which keys may log in as the farm user and no other account". That does not hold as written. sshd runs `AuthorizedKeysCommand` for every login user, with `%u` set to that user. The drop-in D8 describes sets the command globally, not under a `Match User <farm user>` block.
- Counterexample: a peer run or the farm user compromises `/var/lib/lymfarm/lym`, which the farm user can write. It then prints a key line when `%u` is the operator's own WSL account.
- The attacker logs in as the operator, and the operator's sudo gives root in the distribution, which reaches the Windows host.
- `PermitRootLogin no` blocks only root itself.
- Fix: scope `AuthorizedKeysCommand` to a `Match User` block for the farm user. Also have the root-owned wrapper check `%u` before it execs anything. The first acceptance criterion for D8 should cover a login as another user.

**BLOCKING — D12 and D13: a fresh machine cannot make the offer that pinning-by-yes needs.**
D12 has the peer services exchange "the same public data a `lympeer1.` token holds". D13 pins the peer's release key on the yes "when this machine pins none".
- But `peerengine.MakeOffer` refuses on a machine that trusts no release key: `requireTrust` in `internal/peerengine/offer.go` says to run `lym machine release trust` first.
- So a fresh farm machine, which is the case D13 is meant to fix, never produces an offer. Discovery stalls, and the hand pin the entry wants removed is still needed.
- The record has to decide that an offer may carry no release key, and say what the other side then checks.

**MEDIUM — D13: "pins none" is the wrong test for pinning.**
`lymrelease.Trusted` returns this machine's own public key when it has a release key and no pin. So a hub machine that signs its own releases, such as Neve, has no pin.
- Counterexample: Neve approves a peer whose offer names another key. Under D13 the yes pins that key, and Neve stops trusting its own deploys.
- The condition should be "trusts no key": neither a pin nor a release key of its own.

**MEDIUM — D5 and D6: the sshd tests cannot reach a re-executed test binary as written.**
- D5 dispatches helper roles by an environment variable and refuses a positional first argument.
- sshd passes `AuthorizedKeysCommand` none of the test's environment.
- A forced command gets sshd's login environment, and its argument vector is positional (`farm entry <peer>`, `farm keys %u`).
- So the D6 tests of D8's keys command and of `lym farm entry` would exit 2 or dispatch nothing.
- The record needs a root-owned wrapper in the container that sets the helper role, or a dispatch by `argv[0]`. Otherwise its claim that no module test builds `lym` breaks.

**MEDIUM — D6 and D7: the sshd test silently never runs when its tier goes to the farm.**
- On the farm, a run is a subordinate id inside the runner's user namespace, with no subordinate id range of its own and no `newuidmap` grant. The D6 test skips there.
- The farm counts a skip for local rerun only when its reason says a program is not on PATH, names Landlock, the user bus or tenter's approval store, or says the test was skipped inside a farm run (docs/gate-farm.md). "No subordinate id range" is none of these.
- So a farm-placed tier1 leaves the test skipped and never runs it on the hub. The record should require the skip reason to be one the farm reruns on the hub's machine.

**MEDIUM — D11: `lym peer start` under a strand can undo the operator's `serve off`.**
- D11 records the serving mode and starts the farm server, and it runs under a strand.
- Today `lym peer serve on|off` goes through `refuseGrant` and is refused under a strand.
- Counterexample: the operator runs `lym peer serve off`. An orch, maybe acting on an injected message, runs `lym peer start`, which records the serving mode and serving resumes.
- The bound "grants nothing" does not cover this. D11 should never change an existing serve switch or mode, and should refuse a mode change under a strand.

**MEDIUM — D11 and D10: under a strand the verb starts processes outside lym's memory caps.**
- `systemctl --user enable --now` is run from an orch strand.
- The hub's guard refuses agents the user session bus for exactly this reason: processes it starts run outside lym's memory caps.
- The record states no bound for this, and the shell guard is bypassed because lym's own code makes the call.

**MEDIUM — D14: the move table may not reach the machine layer the seen fault lives in.**
- The seen fault was a `gate.farm.slots` override in the machine layer.
- A grep of `internal/hubreconcile` found no reference to the machine layer.
- If the move table covers hub layers only, the old machine override survives. A machine file holding a removed key may then be refused, or the key may be silently ignored, which the record does not say.
- D14 should state the move table's reach over machine layers, which live in the per-user directory, and the acceptance criterion should test a machine-layer entry.

**MEDIUM — D9: the Windows-share path is an unpinned tool fact.**
"The Windows script is reached at the distribution's `\\wsl.localhost\<distro>\…` path" is stated with no evidence, on a distribution set to `[automount] enabled=false` and `[interop] enabled=false`. The whole no-copy design rests on it, so it needs a pinned source: WSL's documentation or an observed run.

**MEDIUM — D10 and D9: the logon task makes the operator's user a passwordless route to root.**
- At each logon the elevated task runs the operator's own `lym` in the distribution as root, and that file is writable by the operator's WSL user.
- So whoever controls that user becomes root at the next logon with no sudo password, and root there reaches the Windows host.
- "A root step never executes a file the farm user can write" holds. The widening to the operator's user is not stated as a bound.

**MEDIUM — D3 and D4: the farm server's slot pool has no home.**
- `internal/farmserve` uses `gateslot.Pool` and `gateslot.Holder` for its own scheduler, and D14 changes that pool's size.
- D3's interface covers jobs only, and D4's list of counterparts has no slot pool.
- D2 keeps `gateslot` in lym, so the server loses its pool and the record does not say where it goes.

**LOW — D12: a discovery package breaks the route test's allowed list.**
- "Discovery speaks `farmwire` framing". `TestFarmRunRoute` admits only listed `farmwire` importers, and D2's route-test criterion names only the moved packages.
- A discovery or peer-service package importing `farmwire` breaks the test unless the list grows. The record should say so.

**LOW — D12: keys made for pending offers outlive their expiry.**
- A key is made for each pending asker. The pending cap and expiry drop the offers but not the keys.
- Tailnet churn therefore grows `lym-credentials` without bound.

**LOW — D12: a pending offer under an approved peer's name.**
- A tailnet node announces an approved peer's machine name.
- The record does not say the pending offer leaves the approved entry untouched. The pairing code catches a re-approval, but an approved entry overwritten without one does not reach the operator.

**LOW — D12: hub origins reach shared nodes.**
- The bound "only tailnet members learn hub origins" includes nodes shared into the tailnet from other accounts.
- Those nodes see origins and can fill the pending cap, so pending offers from the operator's real peers are pushed out.

**LOW — D5: lym production code could import the module's test-support package unchecked.**
The enforcement test in `internal/testkit` only catches imports under `internal/testkit/`, so nothing stops it.

Claims attacked:
- **Held:**
  - D1's path-based internal rule and the `replace` build.
  - The D6 experiment's facts.
  - D8: the farm user cannot write the policy.
  - D9: the never-run-farm-user-file part.
  - D10: farm-user restart on demand.
  - D13: pairing code detects a substituted offer.
  - D13: the strand refusal stays; `internal/shellguard/rows.go` has a row naming the approve verb.
  - D16: release only over approved links.
  - D3: `farmlisten`'s only `configengine` call builds a message.
- **Broken:**
  - D8: the no-other-account bound.
  - D12 and D13: the fresh-machine offer.
  - D13: the pin condition.
  - D5 and D6: helper dispatch under sshd.
  - D6 and D7: the farm skip.
  - D11: the serve switch.
  - D14: the machine layer.
  - D3 and D4: the server's slot pool.
- **Unpinned:**
  - D9: the `\\wsl.localhost` path.
- **Bounds unstated:**
  - D10: the operator user's route to root.
  - D11: processes outside lym's memory caps.
  - D12: key growth, name collision and shared nodes.

Tool calls:
1. One grep across `internal/shellguard`, `internal/farmlisten`, `internal/hubreconcile`, `internal/peerengine/offer.go` and `internal/lymrelease/trust.go`. My context did not hold whether the shell guard covers the approve verb, whether the listener reads config live, whether reconcile touches machine layers, how `MakeOffer` treats a machine trusting no key, or how trust works with no pin.
