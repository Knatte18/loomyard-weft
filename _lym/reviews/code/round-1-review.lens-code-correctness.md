```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running the diff's functions and error paths against concrete inputs.

## Cases run

| Function or branch | Case run | Result |
|---|---|---|
| `checkPackages` / `packageNamePattern`, setup script install | name `openssh-server-` | **wrong, F1** |
| `ReadOffer` | origin holding newline or ESC bytes | **wrong, F2** |
| `Discovery.link`, `exchange` | a third tailnet host replaying an approved peer's name and public key | **wrong, F3** |
| `approvePending`, `Approve` offered path | accepted hub missing from the new offer | **wrong, F4** |
| `approvePending` / `approvalText` | `--hubs` value with a leading space or credentials | **wrong, F5** |
| `removePending`, `runApprove` routing | `--offer` approval while a pending offer exists | **wrong, F6** |
| `joinLacks` | `discovers=false` with a meeting that does not approve | **wrong, F7** |
| `joinApprovals` | approved peer with a pending hub-added offer | **wrong, F8** |
| `Approve` steps after the record update | `WritePin` fails | **incomplete, F9** |
| `link` conn timing | 10 s silence against a 5 s heartbeat | **fragile, F10** |
| `Discovery.refresh` with open links | peer becomes tagged or leaves the status | **wrong, F11** |
| `Kick` / `dialAll` | kick while a dial round runs | **wrong, F12** |
| `undeclinedHubs` against `hubAnswered` | declined hub's packages reordered | **wrong, F13** |
| `noteExchange` | one failing peer beside one succeeding peer | **wrong, F14** |
| `PairingCode` | swapped order, one or no release key, two different keys | correct |
| `RecordPending` | same key, ninth from one source, 65th shared or unshared | correct |
| `DiscoveryKey`, `dropMarkedPastCap`, `removePeerKey` | existing key, 257th mark | correct |
| `takePending` | zero, one, two offers, stale digest | correct |
| `BuildOffer`, `EncodeOffer`, `MakeOffer`, `WithHost`, `OfferLogin`, `SSHDAnswers` | no trusted key, hostless, no port, no sshd | correct |
| `Start`, `LackingRootSteps`, `approvedPackages` | bad name, no packages | correct |
| `needsApproval` | new key, hub added, package added, trusting none | correct |
| `ownOffer`, `recordWhenNeeded`, `readPeerOffer` | WSL, hub reader error, full store, name mismatch | correct |
| `Run`, `bind`, `accept`, `stop` | changed address, failed read, listen error, full slots, install | correct |
| `pushRelease`, `ownLinkFrame`, `receiveRelease`, `spoolPart`, `frameRate` | no release, wrong key, dev build, bad offset | correct |
| `dropLink`, `ReadMeetings`, `RecordMeeting` | replaced link, absent file | correct |
| `tailnet.Read`, `Parse`, `Discovers`, `Dials`, `Admits` | no program, failed run, no address, tagged | correct |
| `InWSL`, `distroAddress` | interop off, no interface | correct |
| `peerServiceTestFlags`, `runPeerServiceMode` restart, `runDiscovery` | non-loopback, one flag, `ErrInstalled` | correct |
| `runOffer`, `offeredHubs`, `offerPackages`, `hubFactsReader.Hubs` | WSL, unreadable hub | correct |
| `runJoin` service start | not started, inactive unit | correct |
| gatecli wording functions | lacking list | correct |

## Findings

**F1. MEDIUM, design.** `lymnet/peerengine/offer.go` (`packageNamePattern`), installed by `setup.go:361`.
- The pattern admits a trailing `-`, which `apt-get install` reads as "remove".
- A peer's offer naming `openssh-server-` passes `ReadOffer`, `checkOffer` and `approvedPackages`. dpkg lacks a package of that name, so it lands in `$missing`. The root script then runs `apt-get install -y … openssh-server-`, which removes `openssh-server`.
- `.` and `+` can also make apt treat an unknown name as a pattern (from apt's behaviour, not run here).
- Evidence: `setup.go:357-361`, pattern at the diff's `offer.go`.

**F2. MEDIUM, design.** `lymnet/peerengine/offer.go` (`ReadOffer`), shown by `internal/peercli/approve.go` (`approvalText`).
- Hub origins from the other machine are only trimmed and stripped of credentials. Newlines and terminal escapes survive.
- `approvalText` prints them with `%s`, so a crafted origin can erase or fake hub and package lines in what the operator says yes to.
- `ReleaseKey` also survives embedded newlines, since Go's base64 decoder ignores them.
- Evidence: `record.go:413-425` (`cleanOrigins`), `approve.go` `approvalText`.

**F3. MEDIUM, design.** `lymnet/peerservice/link.go` (`link`), `exchange.go`.
- A link opens on the peer's claimed name and public key alone. The token is public and nothing proves possession of the private key.
- An approved peer's public key can be had by saying hello to that peer under this machine's name.
- Any admitted host (in WSL, anyone the port proxy lets in) can then hold a link as the approved peer. It can replace the real link, take release pushes and send releases, which are still signature-checked.
- This breaks D12's "A link stays open only between approved peers".
- Evidence: `exchange.go` (`discoveryToken`, handshake), `link.go` `approvesPeer` and held-link replacement.

**F4. MEDIUM, design.** `internal/peercli/approve.go` (`approvePending`, `undeclinedHubs`), `record.go:212-239`.
- Without `--hubs`, the accepted set is the offer's hubs only. An already accepted hub absent from the offer is dropped and its port parked, and the text shown never says so.
- A hub can be absent because the other side's config or origin did not read at that moment, or because it was accepted by `--hubs` without being offered.
- With `--hubs` naming such a hub, its recorded packages are also erased.

**F5. LOW, design.** `approve.go` (`approvalText`).
- `--hubs` values are matched against offer origins before `cleanOrigins`.
- `--hubs "a, b"` shows `b: none`, yet `Approve` trims it and records b's packages for the root step.

**F6. LOW, design.** `record.go:273-277`.
- Only a pending-path approval removes the pending offer. After `approve --offer`, the offer stays for up to 7 days.
- `approve <m> --slots 2` then takes the pending path with the stale offer. In the two-pending case it keeps refusing with `ErrTwoPendingOffers`.

**F7. LOW, design.** `internal/peercli/join.go` (`joinLacks`).
- `case !discovers` comes before `!meetings[met].Approves`. A WSL machine, which its peers dial and which records meetings, never gets "does not approve this machine yet".
- It is also told to use the token flow after a meeting. Card 12 lists the non-approval lack independently.

**F8. LOW, design.** `join.go` (`joinApprovals`).
- A peer approved in the record with a pending offer (hub or package added) gets no approval named, although D13 asks for one.

**F9. LOW, design.** `record.go:266-277`, `approve.go`, `verbs.go` (`runApprove`).
- When `pinWhenTrustingNone` fails, `Approve` returns before `unmarkKey` and `removePending`, and both verbs skip `SyncLinkLine`.
- The named way forward (`release trust`) repairs none of these. The mark can later evict an approved peer's key once its pending offer expires.

**F10. LOW, design.** `exchange.go` (`exchangeSilence`), carried into `link.go`.
- The long-lived link keeps the exchange's 10 s silence bound with a 5 s heartbeat.
- `heartbeats` skips a tick after any sent frame, so the quiet gap can reach about 10 s, plus jitter. A loaded machine then drops the link. `DefaultTiming` uses a minute for this reason.
- Evidence: `farmwire/heartbeat.go:29-50`.

**F11. LOW, design.** `discovery.go` (`refresh`, `bind`), `link.go` (`stillApproves`).
- An open link is checked only against the record. A peer that becomes tagged or leaves the status, or a self that becomes tagged, keeps its link and is still answered, against D12's tagged bound.

**F12. LOW, design.** `discovery.go` (`dialAll`, `Kick`).
- A kick during a running dial round is dropped by the `dialling` flag, although `Kick`'s comment says it is kept for the next pass. A new approval then waits up to a minute.

**F13. LOW, design.** `approve.go` (`undeclinedHubs`).
- It compares declined packages with `slices.Equal`, while `hubAnswered` compares sorted.
- After a reorder of `gate.farm.packages`, the next plain yes accepts the declined hub.

**F14. LOW, design.** `discovery.go` (`noteExchange`).
- All peers share the `exchange` warning key. A succeeding peer ends the episode, so a persistently failing peer warns at every recheck.

## Tool calls
- `grep` around `apt-get install -y` in `peerengine/setup.go`: my context had only the single line, not how `$missing` is built.
