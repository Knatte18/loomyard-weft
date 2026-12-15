# Card 6 — farmcore-peer-choice

**Create:**
- `plan:internal/farmcore#Endpoint` -> `type Endpoint struct`
- `plan:internal/farmcore#ParseDestination` -> `func ParseDestination(destination string) (Endpoint, bool)`
- `plan:internal/farmcore#PeerEntry` -> `type PeerEntry struct`
- `plan:internal/farmcore#PeerFacts` -> `type PeerFacts struct`
- `plan:internal/farmcore#PeerBar` -> `type PeerBar int`
- `plan:internal/farmcore#PeerChosen` -> `const PeerChosen PeerBar = iota`
- `plan:internal/farmcore#PeerNoneApproved` -> `const PeerNoneApproved PeerBar = 1`
- `plan:internal/farmcore#PeerSSHUnmatched` -> `const PeerSSHUnmatched PeerBar = 2`
- `plan:internal/farmcore#PeerUnlisted` -> `const PeerUnlisted PeerBar = 3`
- `plan:internal/farmcore#PeerUnreachable` -> `const PeerUnreachable PeerBar = 4`
- `plan:internal/farmcore#PeerChoice` -> `type PeerChoice struct`
- `plan:internal/farmcore#ChoosePeer` -> `func ChoosePeer(facts PeerFacts) PeerChoice`
- `plan:internal/farmcore#AdmitFacts` -> `type AdmitFacts struct`
- `plan:internal/farmcore#Admission` -> `type Admission int`
- `plan:internal/farmcore#Admitted` -> `const Admitted Admission = iota`
- `plan:internal/farmcore#AdmitServingOff` -> `const AdmitServingOff Admission = 1`
- `plan:internal/farmcore#AdmitPeerUnapproved` -> `const AdmitPeerUnapproved Admission = 2`
- `plan:internal/farmcore#AdmitOriginUnaccepted` -> `const AdmitOriginUnaccepted Admission = 3`
- `plan:internal/farmcore#Admit` -> `func Admit(facts AdmitFacts) Admission`
- `plan:internal/farmcore#BarNoPeer` -> `const BarNoPeer Bar = 2`
- `plan:internal/farmcore_test#TestChoosePeer` -> `func TestChoosePeer(t *testing.T)`
- `plan:internal/farmcore_test#TestAdmit` -> `func TestAdmit(t *testing.T)`

**Edit:**
- `internal/farmcore#RunFacts`
- `internal/farmcore#RunBar`
- `internal/farmcore_test#TestRunBar`

**Extends:**
- `internal/farmcore/doc.go`

**Intent:**
The placement facts of D1, D3 and D4 as pure rules in `internal/farmcore` (the record's Constraint), in a new file beside `placement.go`, with no I/O and no import outside farmcore's own.

`ParseDestination` reads an SSH destination as `gateslot.CheckFarmSSH` admits it, `ssh://user@host[:port]` or `user@host`, into an `Endpoint` of user, host and port, port 22 when none is named; an unparseable one reports false.
`PeerEntry` is a peer the sender's record approves: its name and SSH destination, empty for a peer that takes no inbound connection.
`PeerFacts` holds this machine's own name, the farm user's name (the caller passes `lymdirs.FarmUserName`, so farmcore imports no lymdirs), the hub's `gate.farm.peers` list, `gate.farm.ssh`, and the approved entries.
`ChoosePeer` returns the `PeerChoice`: the chosen peer's name and SSH destination, the bar, how many entries `gate.farm.ssh` matched, the hub's peers no entry approves, and the approved candidates it skipped as unreachable.
Its rules, in order:
1. No approved entry: `PeerNoneApproved`.
2. The entries whose destination matches `gate.farm.ssh` by user, host and port (both through `ParseDestination`) are found.
   With `gate.farm.peers` empty, anything but exactly one match is `PeerSSHUnmatched`, whose cause names setting `gate.farm.peers`;
   with the key set, an unmatched or ambiguous `gate.farm.ssh` adds no peer and bars nothing.
3. The candidates are the one match, which counts as the hub's first peer, then `gate.farm.peers` in order, each name once and this machine's own name skipped, so one list serves every machine of the hub.
4. A candidate the record approves is reachable when its destination parses and logs in as the farm user; this part starts a farm only as the farm user, and own-user serving is peer-own-user-runner's.
   The chosen peer is the first reachable candidate, and its destination is the one the sender starts and forwards to (card 9).
5. No candidate the record approves: `PeerUnlisted`. Approved candidates, none reachable: `PeerUnreachable`, naming each skipped peer.
6. Otherwise `PeerChosen`, the zero value.

`RunFacts` gains `Peer PeerBar`; `RunBar` returns `BarNoPeer` when it is not `PeerChosen`.
`BarNoPeer` goes inside `Bar`'s iota block right after `BarFarmOff`, so it takes value 2 and every later bar's value moves up by one; no bar value is stored, and `internal/gatecli/farmroute.go` is the only reader of the bar constants.
The zero `PeerBar` is `PeerChosen` so that the hand-built receivers of placement tests keep their meaning; production sets it on every in-hub gate call (card 9), and `BarFarmOff` still comes first, so with the hub's switch off nothing leaves the machine whatever else is set.

`Admit` is the server's D4 decision for one lease: serving off refuses (`AdmitServingOff`), then a peer the policy does not approve (`AdmitPeerUnapproved`), then a pairing origin the peer's accepted hubs do not hold (`AdmitOriginUnaccepted`); otherwise `Admitted`.
`AdmitFacts` holds `ServingOff`, `PeerApproved` and `OriginAccepted`.

Tests, tier0 table rows: `TestChoosePeer` pins D3's ordering example (`[septim, neve, osl46]` on neve chooses septim, and osl46 once septim is unapproved), the own-name skip, the match counting as the first entry,
zero and two matches with the list unset as `PeerSSHUnmatched`, two matches with the list set choosing the listed peer, an unmatched `gate.farm.ssh` with the list set adding no peer,
a chosen peer reached at its own destination with `gate.farm.ssh` empty, an approved candidate whose destination logs in as another user skipped for the next, every candidate skipped as `PeerUnreachable`, no approval at all, and `ParseDestination`'s default port.
`TestAdmit` has one row per admission. `TestRunBar` gains a row: a non-chosen peer bar on a farm that is on returns `BarNoPeer`.
Together they add well under a second to one tier0 run.

**ImpactSummary:** RunBar gains one bar at value 2 whose zero fact keeps every existing caller's verdict; the rest is new pure API with callers only in later cards.
