```yaml
lens: code-correctness
outcome: reported
```

Task: a read-only review of `cbfa46bbb..HEAD` for the correctness of the changed code, tracing each changed function on concrete inputs and failure paths. I traced everything by reading; I ran no tests or builds.

Line numbers in `relay.go`, `link.go`, `localnetwork.go` and `accept.go` come from a fresh read. The other files are cited by function name.

**Functions and cases run**

`lymnet/peerservice/relay.go`
- `introductionsFor`: no other peers, `--relay=false`, a key that cannot be made: correct. Role toward the introduced machine: not correct (F6).
- `introductionBar`: empty key, held name with an unknown key, blocked name, blocked key: correct.
- `readIntroductions`, `takeIntroductions`, `sendIntroductions`: nil list, bad frame, repeated list: correct.
- `openRelayed`: no relays, draining, unreadable record, empty key, peer already linked: correct. Two relays reaching one peer: not correct (F1).
- `tryRelayed`, `dialRelay`, `openLeg`, `dialLeg`: relay away, no login, expired bound, failed naming: correct.
- `askForLeg`, `awaits`, `deliverLeg`: timeout, late delivery, link ending: correct.
- `answerRelay`: connection that itself came through a relay (refused), machine not introduced: correct. Many connections from one peer: not correct (F3).
- `takeRelayRequest`: relayed link, rate exceeded, undecodable body: correct. Many long-lived requests: not correct (F3).
- `answerRelayRequest`: peer missing, no login, onward open but the second dial fails (onward is ended): correct.
- `warnRefusedRelay`: a second episode, a name the peer made up: not correct (F5).
- `introducedBy`, `answerRelayed`, `openOnward`: no link, no key, no relay role: correct.
- `joinLegs`, `passOn`, `endOf`, `endLegsNotHeld`: either side closing, context ending: correct.

`localnetwork.go`, `multicast.go`
- `readAnnouncement`: too long, not private, port 0, bad name, bad fingerprint: correct.
- `hear`: own name, repeat: correct. Full table: not correct (F2).
- `forgetSilent`, `recordHeard`, `awaitsAddress`: empty map, failed write, unreadable record: correct.
- `loginsTo`: no host key, unparsable destination, none heard, recorded address already listed: correct. More than three addresses for one key: not correct (F2).
- `ReadLocalFinding`: one entry per machine: correct. A copied name and fingerprint: not correct (F2).
- `ReadHostKey`: dial failure, no key, mismatch: correct.
- Multicast listen, read and close: address change, no interface, partial failure: correct.

Other `peerservice` files
- `link`: context ended, lower and higher rank, equal rank with opposite dial sides, failed meeting record: correct. Equal rank with the same dial side: not correct (F1).
- `dialPeer`, `nameConnection`, `callerOf`, `passBytes`: dial failure, nil parts, early close: correct. A relayed connection's zero address matches no tailnet node.
- `moveFarm`, `openFarms`: `Calls` nil, zero, above zero, read error: the connection is kept or moved correctly.
- `dialSSHPeers`: no peers, unreadable record: correct. Kick during a round: not correct (F7).
- `dialSSHPeer`: failed start, new address recorded, refused login: correct. Refused host key of a LAN peer: not shown (F8).
- `drain` (unchanged), called with active relayed runs: not correct against the docs (F4).

`peerengine`, `farmlisten`, `gatecli`, `peercli`
- `learn`, `rename`, `samePeerLearned`, `admit`, `removeEntry`, `Leave`, `RecordSSHDestination`: new key, held name, blocked, second relay, no matching entry: correct.
- `admit`, `leave`, `uncount`, `startDrain`: double leave, leave after drain: correct. `hold` and `drop` set single fields of `link.record`, so `Calls` survives.
- `State.For`, `Calls`: no listener, unnamed peer: correct.
- `AwayRelays`, `RelayAwayCause`, `notConnected`, `relayAwayCause`: none, one, several, read failure: correct.
- `loginTo`, `openAdmission`, `runJoinOverSSH`, `foundMachineOf`, `addLocalNetwork`: none found, several claiming, empty user, answer of no, write and close errors: correct. `sshdest.Parse` decodes the user, so `LoginAt` does not encode it twice.

**Findings**

F1. MEDIUM, `design`, `relay.go:254-279` with `link.go:215-227`. Two relays that reach the same peer make two links that replace each other.
- `wanted` is keyed by relay and machine, and `linkedTo` is checked only before the tries start, so both exchanges can finish.
- Both have rank 0 and the same `dialled` side, so no case in `link`'s switch returns and the later one closes the earlier.
- If the two ends finish in opposite orders, each closes the connection the other kept. Both links drop and the tries repeat.

F2. MEDIUM, `design`, `localnetwork.go:245` (`hear`), `:317` (`loginsTo`), and `ReadLocalFinding`. Forged announcements crowd out real ones, beyond D17's bound of "at most a line in the list and an SSH dial".
- 64 forged entries kept fresh make `hear` drop every new real machine or address.
- `loginsTo` tries only the three most recently heard addresses for a host key. The fingerprint is announced publicly, so newer forged addresses keep a peer's real new address untried.
- `ReadLocalFinding` keeps the latest address per name and host key. A copied announcement therefore hides the real address, and join by name fails at the host key check.

F3. MEDIUM, `design`, `relay.go:479-496` (`takeRelayRequest`) and `answerRelay`. Nothing limits how many relayed connections one peer can make this machine hold.
- Joined connections run on `linkWork`, outside the exchange slots.
- `relayFrames` limits the request rate, not the number open, and does not cover connections the peer dials itself.
- On a relay, each holds two legs, and each leg may be an ssh process.

F4. LOW, `design`, `drain.go` `drain`. A relay that drains does not wait for runs it carries between two other machines.
- It waits for its own farm server and its own hubs' runs, so installing a release on the relay cuts active relayed runs.
- `docs/gate-farm.md` says the service "waits until no run it carries is active". D18 accepts a lost verdict when a relay goes away, hence LOW.

F5. LOW, `design`, `relay.go:537-539`. `warnRefusedRelay` never clears its warning.
- No `clearWarning` call uses the key `"relay "+from+" "+machine`, so only the first refusal is logged as a warning, though the comment says "once per episode".
- `names.Machine` arrives unvalidated from the peer, so made-up names grow `d.warnings` without limit.

F6. LOW, `design`, `relay.go` `introductionsFor`. `Sends` and `Farms` describe the machine's role toward the relay, not toward the peer it is introduced to. A machine that farms only for `alpha` is introduced as not farming. No receiver reads either field today, so nothing breaks yet.

F7. LOW, `design`, `sshlink.go` `dialSSHPeers`. A newly heard address does not start a dial while a round is running. The kick is lost while `sshDialling` is set, so the address waits up to a minute, though `doc.go` says it starts a round at once.

F8. LOW, `design`, `sshlink.go` `dialSSHPeer`. A refused host key is not recorded for a peer found on the local network, so the list shows only "away". The docs say "A refused login or host key shows in `lym peer list`". The code comment says the omission is deliberate, so the docs may be the side to change.

**Tool calls (2 of 6)**
1. `tailnet/status.go` `NodeAt`, `sshdest.Parse`, `validateMachineName`, `farmlisten` `linkOf` and part of `socket.go`: callees the manifest did not include.
2. `farmlisten/accept.go` `hold` and `drop`, plus a search for every `Calls` write and every `clearWarning` key: callees and call sites outside the manifest. The same call also printed spans of `relay.go`, `link.go` and `localnetwork.go` that I had read before my context was summarized, because the summary kept only approximate lines.
