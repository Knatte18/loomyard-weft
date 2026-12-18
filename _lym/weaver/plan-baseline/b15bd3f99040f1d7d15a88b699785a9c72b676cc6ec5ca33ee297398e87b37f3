# Card 12 — peer-join

**Create:**
- `plan:internal/peercli#runJoin` -> `func runJoin(ctx context.Context, out io.Writer, d deps, peer string) int`
- `plan:internal/peercli#joinLacks` -> `func joinLacks(record peerengine.Record, pending []peerengine.PendingOffer, meetings []peerservice.Meeting, peer string, discovers bool) (here, there []string)`
- `plan:internal/peercli#discoversHere` -> `func discoversHere(ctx context.Context) bool`
- `plan:internal/peercli#TestPeerJoin` -> `func TestPeerJoin(t *testing.T)`

**Edit:**
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#newCommand`
- `internal/peercli#newHarness`
- `internal/peercli/doc.go`

**Uses:**
- `plan:lymnet/peerservice#ReadMeetings`
- `plan:lymnet/peerservice#RecordMeeting`
- `plan:lymnet/peerservice#InWSL`
- `plan:lymnet/tailnet#Read`
- `plan:lymnet/tailnet#Status.Discovers`
- `plan:lymnet/peerengine#PendingOffers`
- `lymnet/peerengine#LackingRootSteps`
- `lymnet/peerengine#RecordPeerServiceStarted`
- `lymnet/farmserve#UnitStarts`
- `lymnet/farmserve#UnitStarts.PeerService`
- `lymnet/farmserve#StartOutcome`
- `lymnet/testkit/farmkit#NewSystemd`
- `lymnet/testkit/farmkit#Systemd.SetState`
- `internal/peercli#wslDistro`
- `internal/peercli#rootStepsNote`
- `internal/peercli#lackingRootSteps`
- `internal/agentname#FormatMachineAddress`
- `internal/agentname#RoleOrch`

**After:**
- `8-offer-exchange`
- `10-release-link`
- `11-approve-by-pairing-code`

**Intent:** D15: `lym peer join <machine>`, the orch's verb for the groundwork, which approves nothing.

`newCommand` adds `join <machine>` with the operator audience and a `Long` under the byte cap that says what it reads, what it may start and that the approval stays the operator's on each machine.
`deps` gains `discovers func(ctx context.Context) bool`, which `productionDeps` wires to `discoversHere`: false in a WSL distribution (`peerservice.InWSL`) and when `tailnet.Read` fails, `tailscale` included, and otherwise `Status.Discovers`; `newHarness` sets it true.
`runJoin`:
refuses inside a tent, naming the way forward: run it from a shell outside the tent, or have the orch run it; it runs under a strand;
reads the record, the pending offers of the machine, the peer service's meetings (`ReadMeetings`), the lacking root steps through `lackingRootSteps` with `farmUserPending` false, which hands `peerengine.LackingRootSteps` the distribution name `d.wsl` returns and whether this machine discovers (`d.discovers`);
when the record's `PeerService` is set, starts the peer service through `farmserve.UnitStarts.PeerService` over `d.units`, which leaves a running one as it is, and reports the outcome; when it is not set, starts nothing and names `lym peer start` as a lack here.
`joinLacks` names what each side lacks:
here, the peer service not started, each lacking root step with its command through `rootStepsNote`, and no pending offer and no approval of the machine;
there, with no meeting of the machine yet: `lym peer start` on that machine, and, since this machine cannot read whether the other discovers, the sentence that a machine off the tailnet, a tagged node or a second WSL distribution keeps the token flow;
when this machine does not discover (`discovers` false: no tailscale, a tagged node, or a WSL distribution, which only the other side dials), the token flow in place of the meeting: `lym peer offer <this machine> --ssh …` on that machine and `lym peer approve <machine> --offer <token>` here;
and a meeting in which it does not approve this machine.
The output ends with `approvals`: `lym peer approve <machine>` on this machine, unless the record approves it, and `lym peer approve <this machine>` on that one, unless its last meeting approves this one, each named as the operator's at a terminal.
It names `lym creel post <machine>::<shortname>:orch "<text>"` as the way to ask that machine's orch to run `lym peer start` there, for a machine whose orch takes creel's machine mail.
`<machine>` is the peer's name and `<shortname>` stays a placeholder for the hub on that machine, since this repository's shortname is no other hub's;
the address is composed with `agentname.FormatMachineAddress(peer, "<shortname>:"+agentname.RoleOrch)`, with no literal shortname.

Bound: it approves nothing, writes no record, policy, pending offer or meeting, and starts the peer service only where a `lym peer start` started it before; under a strand it may start that service, which grants nothing (card 8).

Test, tier0, about 0.3 s: `TestPeerJoin`, rows over `newHarness` with units over `farmkit.NewSystemd(t)` and seeded state, meetings recorded through `peerservice.RecordMeeting`, each asserting the envelope's lacks and approvals, the recorded systemd calls, and the record and policy files' bytes unchanged:
a record with no `PeerService` names `lym peer start` here and makes no `systemctl --user start` call;
a record marked by `RecordPeerServiceStarted` with the peer service's unit loaded and inactive starts it through `systemctl --user start` once;
a pending offer of the machine and a meeting in which it does not approve this one name the approval on both machines;
a meeting in which both approve and a record approving the machine name no approval;
no meeting names `lym peer start` there; with `discovers` false it names the token flow in its place;
inside a tent it is refused; under a strand it runs.

`doc.go` lists `join`, its strand and tent rules and its bound.

**ImpactSummary:** One new read-mostly verb in peercli with one new seam; no other verb changes.
