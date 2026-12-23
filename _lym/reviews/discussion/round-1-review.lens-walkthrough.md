```yaml
lens: walkthrough
outcome: reported
```

Task: walk each decision's mechanism end to end (walkthrough lens).

**Decisions walked**

| Decision | Case | Purpose met? |
| --- | --- | --- |
| D1 | New Linux machine C joins with `--farm-for neve`, naming a machine the join itself finds | No, see F2 |
| D2 | Neve sends to Septim; Septim checks at the lease | Met |
| D3 | C joins the tailnet beside Neve, both native Linux | Met |
| D4 | Fresh WSL farm: join, Windows script, join again | Not reliably, see F5 |
| D5 | OSL46 joins `--ssh` to Septim, and the reverse case from the machine in the group | Met |
| D6 | OSL46 holds the login and runs go both ways; a tailnet sender dials | Met |
| D7 | Farm-user Septim takes a release, then the new server fails | No, see F3 and F4 |
| D8 | Neve blocks Septim on the tailnet; then `forget` or `--remove` on an SSH-linked peer | Tailnet met; SSH not, see F7 |
| D9 | First join with no `--slots`; pool shared by two senders | Met |
| D10 | C links by itself and posts mail | Met |
| D11 | C joins while WSL Septim is the only peer online | No, see F1 |
| D12 | Hub with `gate.farm.enabled` true and old keys in its file | Met |
| D13 | Own-user laptop with swap on, started through the unit | Met |
| D14 | Each removed verb and its replacement | Met |
| D15 | Tailnet pair Neve and Septim upgrades; then a pair joined over SSH alone | Tailnet met; SSH-only not, see F6 |
| D16 | Glossary lines against D1 to D15 | Met |

**Findings**

**F1. MEDIUM, design. D4 and D11: a WSL peer never gives a joining machine the release key.**
- D11's first round asks each peer for name, node and release key, and says the asker has not joined.
- The asker holds no key Septim knows, so D4 has Septim tell it "this machine's own name and key and nothing more".
- With Septim the only peer online, the join is shown no release key and pins none. C then takes no release until a later join.
- Septim is always reached through the port proxy, so this is the ordinary case for a WSL farm.
- Fix: let the D4 answer carry the release key and state that bound, or have D11 say a WSL peer names none and what the join then prints.
- Evidence: `decision-record.md:110-114`, `:240-248`; `lymnet/peerservice/discovery.go:319-326` (WSL admits every connection).

**F2. MEDIUM, design. D1 and D11: the join has no peer key to bind a name to.**
- D1 lets `--farm-for` and `--trust-orch` name a machine "found and shown in that same join", and binds the name to that machine's key.
- D11's round fetches name, node and release key, not the machine key.
- Keys are made per peer, and D11 also says no peer records the asker. So the record does not say that a key handed out in the round is the one the later link proves.
- The binding then rests on the name alone, which D1 rules out, or on a key that may differ.
- Fix: state that the round returns the peer's key for the asker and that the peer keeps that key, or bind to the node id until the first proven link.
- Evidence: `decision-record.md:47-48`, `:241-243`; `lymnet/peerservice/exchange.go:97-99` (`DiscoveryKey` makes a key per named peer).

**F3. MEDIUM, design. D7: the farm has no earlier release to swap back to.**
- D7 has the peer service put "the release that served before back the same way", so it needs that release's manifest, signature, plugin tar and `lym`.
- `Install` replaces the operator's `lym` by rename and overwrites the release directory. It keeps no previous copy.
- The farm login does keep the previous ones, but in the farm user's 0700 install directory, which the operator's service cannot read.
- Today the sender holds the kept release in `peers/deploys/<peer>/`, and D7 ends sender deploys.
- On the first upgrade, today's service does the installing, so a later rule to keep a copy comes too late for that step.
- Fix: say who keeps the earlier release and from when, and what happens on the first upgrade, when none is kept.
- Evidence: `decision-record.md:189-194`; `lymnet/lymrelease/install.go` `installParts` and `storeRelease`; `lymnet/peerengine/login.go:124-128`; `lymnet/farmlisten/deploy.go:177-196`.

**F4. MEDIUM, design. D7: the fallback install can kill a healthy, busy farm server.**
- A release arrives while a long run is active. The farm user's server takes the shared release only "once its active runs end".
- D7's bound counts from "no server serves the release", so it can expire while the server is waiting correctly.
- The peer service then asks for `release-install`, which sends the server SIGTERM and cuts the run.
- D7's own rule for the peer service's restart waits for relayed connections, so the two halves disagree.
- Fix: start the bound only when no server runs or the server is idle, or state that a run may be cut.
- Evidence: `decision-record.md:189-198`; `lymnet/farmserve/sharedrelease.go` `takeShared` (`holdForUpdate`); `lymnet/peerengine/setup.go:244-261`.

**F5. MEDIUM, design. D4: running the Windows script does not start a once-a-minute feed.**
- The script registers the logon task but does not start it. Its step 6 runs the logon steps once, in the foreground.
- Those steps are a one-shot command that exits, so a feed handed over there is stale after three minutes.
- If the once-a-minute loop is put in those steps, step 6 never returns and steps 7 to 10 never run.
- D4 has the operator run the script and then the join. A join more than three minutes later learns no peer until the next Windows logon.
- The live trial's step "Septim's Windows script has run again" meets the same gap.
- Fix: state that the script leaves a running feed behind, apart from the steps it runs once.
- Evidence: `decision-record.md:106-119`; `lymnet/peerengine/windowssetup.go:45-75`, `:124-132`.

**F6. MEDIUM, design. D15 and D7: an SSH-only pair with a farm-user farm is left with a farm server of today's build.**
- D15 has the operator install the new `lym` on both machines and run one join.
- That replaces the operator's `lym`. The farm user's `lym` changes only by a signed release or by the peer setup script.
- A hand-installed build that matches no held release is not shared, so D7 has no release to put in.
- The peer service then asks today's farm entry to `start`, which needs a hub's pairing on stdin and refuses without one.
- The one step D15 names does not bring gate runs back.
- Fix: have D15 name the peer setup script on a farm-user farm, or have the join list it as lacking when the farm user's `lym` differs.
- Evidence: `decision-record.md:319-321`; `docs/gate-farm.md` "A farm user's server follows its machine's release"; `lymnet/farmserve/entry.go` `startForPeer`.

**F7. LOW, consistency. D8: "learned anew" does not hold for a peer linked over SSH.**
- After `forget` or `block --remove`, D8 says the machine is let in again and learned anew.
- An SSH peer is learned only by `lym peer join --ssh`, so nothing brings it back by itself.
- D8 also does not say that the peer's `authorized_keys` line goes, as D1 says for `leave`.
- Fix: say that an SSH peer returns only by a new `--ssh` join, and that block and forget remove its key line.
- Evidence: `decision-record.md:205-211`, `:54`, `:129-144`; `lymnet/peerengine/linkline.go:44-91`.

Tool calls: none. Throwaway repositories: none.
