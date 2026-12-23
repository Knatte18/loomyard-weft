# Card 12 — A linked machine's orch is trusted only when the operator named it

**Edit:**
- `lymnet/peerservice#MachineMail`
- `lymnet/peerservice#MachineMail.Deliver`
- `lymnet/peerservice#Discovery.takeLetter`
- `lymnet/peerservice/doc.go`
- `plan:lymnet/peerservice_test#TestJoinedMachinesLinkAndNoOtherDoes`
- `lymnet/testkit/netkit#StandInMachineMail`
- `lymnet/testkit/netkit#StandInMachineMail.Deliver` -> `func (m *StandInMachineMail) Deliver(peer string, trustOrch bool, letter farmwire.PeerMail) (string, error)`
- `lymnet/testkit/netkit/doc.go`
- `internal/creelcli#PeerMail.Deliver` -> `func (m PeerMail) Deliver(peer string, trustOrch bool, letter farmwire.PeerMail) (string, error)`
- `internal/creelcli/doc.go`
- `internal/creelengine#MachineMail`
- `internal/creelengine#Store.DeliverMachine`
- `internal/creelengine#StampMachineTrusted`
- `internal/creelengine/doc.go`
- `internal/creelengine_test#TestStore_MachineInbound`
- `cmd/lym#TestMachineMail_TheStandInAnswersAsTheCarrierDoes`
- `docs/gate-farm.md`
- `docs/overview.md`
- `PATTERN.md`
- `pattern/PATTERN-agent-addressing.md`

**After:**
- `4-join-with-a-role`
- `7-peers-learned`

**Intent:** D10: a link carries orch mail from every peer, stamped `trusted orch` only for a machine named with `--trust-orch`.

`MachineMail.Deliver` of `peerservice` gains the argument `trustOrch`.
`Discovery.takeLetter` reads the record for each letter and passes the `TrustOrch` of the entry whose key is the link's proved key.
A record that does not read passes false.
`creelcli.PeerMail.Deliver` hands it on in the new member `TrustOrch` of `creelengine.MachineMail`.
`Store.DeliverMachine` stamps trusted when the sender is an orch and either the carrier is `<shortname>:SLACK` or the carrier is `<shortname>:PEER` with `TrustOrch`.
So the relay's mail is stamped as today, and a peer service of another build that leaves the member out gets untrusted.
A message already held under its sending id keeps its first stamp, whichever carrier comes second.

The entry of `PATTERN.md` becomes this line, and its background changes the rule's last clause and names `TestStore_MachineInbound` as its holder:

```markdown
- `PATTERN-agent-addressing` — Naming or messaging an agent: names via `internal/agentname`, messages only through creel; authority only for the orch of a trusted hub or of a machine the operator named as trusted, never by a peer link alone. (test) — [background](pattern/PATTERN-agent-addressing.md)
```

Tests, all rows of existing tests:

- `TestStore_MachineInbound`, `tier0`: an orch over the link from a machine not named is stamped untrusted, one named is trusted,
  a driver of a named machine is untrusted, and the relay's orch stays trusted.
  Its row that delivers by the link and then the relay asserts the first copy's stamp. It adds under 0.1 seconds.
- `TestJoinedMachinesLinkAndNoOtherDoes`, tier1: the letter subtest reads the flag the stand-in was handed, with one side named and the other not.
- `TestMachineMail_TheStandInAnswersAsTheCarrierDoes`, tier1, passes the new argument to both.

What it lets through: less than today. The one way to trust is the operator's yes in `lym peer join --trust-orch`, bound to the machine's key.

**ImpactSummary:** Mail of a linked machine loses its trusted stamp until the operator names it; the carrier interface gains one argument with two implementers.

**Commit:** 12: trust a linked machine's orch only when the operator named it
