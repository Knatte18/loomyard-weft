```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to a decision and each decision to its changes.

**Changes → decision**

| Change | Traces to |
| --- | --- |
| `serverkeeper.go`, `serversteps.go`, `unitstarts.go`, keeper wiring in `farmserve/peerservice.go` | D7: start, keep, stop, release put-in |
| `farmserve/entry.go` words `start` and `stop`, `login.go`, `sshwords.go`, `ssh.go`, `farmlogin.go`, `setup.go` key | D7: loopback login with its own key |
| `peerengine/policy.go` `LoginKey`, `ReleaseKey`, one loopback key line | D7: key entry, release key from its own machine |
| `farmserve/release.go`, `connection.go`, `offer.go`, `update.go`, `push.go` on the trusted key | D7: no key from a caller |
| `peerengine/failedrelease.go`, `peercli/list.go`, `peercli/start.go` | D7 and D14: failed record, `peer list`, lift |
| `peerservice/drain.go`, `farmhold.go`, `scheduler.go` pause, `Hub.Runs`, `RelayedRuns`, `cmd/lym/hubfacts.go` | D7: restart on another build |
| Deleted `farmssh.go`, `pair.go`, `farmdeploy.go`, `farmlacking.go`, `farmlisten/deploy.go`, `repin.go` | D7 and D14: sender deploy, swap back, pair and `--repin` go |
| `farmlistenerstart.go`, `farmtoken.go`, `run.go` (a gate call makes the token and records the farm) | forced: these are the surviving parts of `pair` |
| `gate.farm.ssh` readers in `gateslot`, `farmpeer.go`, `peercli/link.go`, `farmcore/peers.go`; template comment | Goal: loses its last reader |
| `RoleFarmStarter`, `lymdirs` farm names, `lymrelease.CheckParts`, `roleRefusal` | forced: left without a caller |
| `hubview` texts and `PairUser`, `probe.go`, `provision.go`, `tools/deploy/release.go`, `farmlisten/state.go`, `removedverbs_test.go` | D14: no message names a removed verb |
| `docs/overview.md`, `docs/python-hub.md`, `docs/hub-view.md`, package docs, four pattern files | forced by the changes above |
| `docs/gate-farm.md` three steps, script named as lacking | D15 |
| `AllowTcpForwarding no`, boot line, value and `BootIDFile` dropped, revision raised, `ssh -R` note | Addition 1 |
| Swap check that closes the move | Addition 2 |
| Added, changed and removed tests | forced by the change each one covers |

No change traces to nothing.

**Decisions → changes**
- **D7, server start, keep, stop and update, loopback login, policy and failed record:** built.
- **D7, lease check of role and hubs:** built. `farmserve/peers.go:112` reads the hubs of the policy entry.
- **D7, the peer service's own restart:** built in part, see finding 1.
- **D14:** built.
- **D15 step 3 and the three steps:** built.
- **`gate.farm.ssh` loses its last reader:** built. The key stays in the template, as the goal says.
- **Export, start, stop and release steps in `farmserve`:** built.
- **Export, failed release record:** built, with another writer than named, see finding 2.
- **Addition 1 and Addition 2:** built.

**Findings**

1. **BLOCKING, `design`, `lymnet/peerservice/drain.go:97` (`waitOutSentRuns`).** The restart does not take "no new run" on the sending side.
   - D7 says the service "first takes no new run and waits until no run it relays is active".
   - A hub with an active run is skipped, so its farm connection stays open. The hub's listener is told nothing and keeps leasing new runs over that connection.
   - A hub whose runs overlap never reads 0, so the restart can wait without end.
   - Evidence: `drain.go`, the `runs > 0` branch that `continue`s; `lymnet/farmlisten/relay.go`, `newRelay`, which refuses on the farm's state and never on the service's drain. `draining` is read only where connections open (`farmconn.go:135`, `farmconn.go:371`, `farmkeep.go:102`).

2. **NIT, `scope`, `lymnet/farmserve/serverkeeper.go`, `start`.** The goal's export has the failed release record "written by lymnet/peerservice", but `lymnet/farmserve` writes it through `peerengine.RecordFailedRelease`.
   - The peer service process is still the writer, and the server steps live in `farmserve`, so behaviour matches D7. Only the named package differs, and `_lym/landing/summary.md` does not mention it as far as my search of it showed.
   - Evidence: the end of `start` in `serverkeeper.go`; the last line of `## Goal` in `_lym/discussion/decision-record.md`.

**Tool calls (4)**
- Decision record, `## Goal` and the added entries: my context held only a condensed version.
- `git diff --stat` over the range: my context held only the totals, not the file list to group.
- Decision record D7, D14 and D15, the hub check's lines and a search of the summary: I needed the exact wording, and the check's site was not in context.
- Hunks of the small outlying files (`hubview`, `runproc`, `lymrelease/install.go`, `tools/deploy` and others): their content had been lost in compaction.

I created no throwaway repository.
