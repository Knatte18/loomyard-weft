```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change to the board entry's goal points and each goal point to the changes that build it.

**Goal points.** The answer key is a decision record alone, with no `Added after Discussion` entry.

| Goal point | Built by | Status |
|---|---|---|
| G1: D17 whole, `lym peer join <machine>`, found machines in the list | C1–C5 | built, one gap (finding 1) |
| G2: D18 whole, `--relay`, relay in the list, what a block or forget drops | C6–C12 | built |
| G3: D16, lines `role` and `relay` | C13 | built; `glossary-core.md` has no line for either term, so it needs no edit |
| G4: local network code in `lymnet/peerservice`, no new package | C1 | built |
| G5: announcement and introduction called by the service loop; `--relay` and join by name for the operator | C1, C4, C6, C9 | built |

**Changes and what they trace to**

- **C1. Announce, listen and record what is heard:** `localnetwork.go`, `multicast.go`, the `Local` and `HostKey` seams, the `netdirs` names, and the wiring in `farmserve/peerservice.go`. Traces to D17.
- **C2. Log in at the announced address:** `loginsTo`, `RecordSSHDestination`, `SSHLink.HostKey`, and the split of `refused()` into login and host key. Traces to D17, "a changed address needs no new join".
- **C3. `ReadHostKey` and the confirmed key in `openAdmission`.** Traces to D17.
- **C4. `join [<user>@]<machine>`, `loginTo` and the announced-name check.** Traces to D17.
- **C5. `found` and `local_network` in the list.** Traces to D17.
- **C6. Introductions, legs and `answerRelay`; new frames, `Relayed` and `PeerVerdict.Relay`.** Traces to D18.
- **C7. `Peer.Via`, relay learning, `rename` and `removeEntry`.** Traces to D18, both the recorded relay and the block/forget drop.
- **C8. Link rank and `linkedDirectly`.** Traces to D18, "a direct link takes the next run".
- **C9. `--relay`, `Record.Relay` and the role text.** Traces to D18.
- **C10. `Calls` in `farmlisten`, `Hub.Calls` and `moveFarm`.** Traces to D18, "an active one finishes where it is".
- **C11. `AwayRelays`, `RelayAwayCause`, `via <relay>` and the gate leaser's `relayAway`.** Traces to D18, "the list and the refusal name the relay".
- **C12. Generalised `sendThroughWriter`, `nameConnection`, `dialPeer`, `callerOf`, `passBytes` and `farmTry.start`.** Forced by C6 and C8, and each has a second user.
- **C13. Glossary `role` and `relay`.** Traces to D16. The new wording of the `run relay` line is forced, since the old one reserved "relay" for the Slack relay.
- **C14. The join question now says "tier runs as the two roles allow".** Forced by C4: the old text, "no tier run passes … until both are on one tailnet", would be false for a join by name.
- **C15. Shortened `join` help.** Forced by C4 and C9, which add text to it.
- **C16. Docs, the three PATTERN files, package docs, the wakeups list, the pinned wire names, the hub-facts ignore list and the tests.** Forced by the traced changes.

No change traces to nothing, so there is no unrequested scope. The packages changed outside the entry's list (`farmlisten`, `farmserve`, `netdirs`, `internal/gatecli`, `cmd/lym`) are all forced by C1, C10 or C11. `lymnet/farmcore` is on the list and unchanged, but nothing D17 or D18 asks for is missing because of it: the refusal names the relay through `internal/gatecli`. I raise neither as a finding.

**Findings**

1. **LOW, `scope`, `internal/peercli/localnetwork.go`, `addLocalNetwork`.** The list hides a found machine that claims the name of a linked peer, even when its host key is another one.
   - D17 says `lym peer list` shows a machine heard and not linked, and that two found machines claiming one name are both listed with their addresses.
   - `known` is true on `peer.Name == machine.Machine` alone. If `septim` is linked over the tailnet and two host keys announce `septim`, the list shows neither.
   - `lym peer join septim` is then refused because two machines claim the name, and the operator cannot see that conflict in the list.
   - A machine reinstalled under its old name is hidden in the same way.
   - Fix: where the linked peer's host key is recorded, hide only the machine with that key. Where several host keys claim a linked peer's name, list them all.
   - Evidence: `internal/peercli/localnetwork.go:116-122` (the `known` test) and `:59-61` (the refusal), and the record's D17 bullets 1 and 4.

Tool calls: none. No throwaway repository was created.
