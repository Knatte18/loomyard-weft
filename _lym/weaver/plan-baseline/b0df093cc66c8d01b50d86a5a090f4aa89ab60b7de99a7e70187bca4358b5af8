# Card 11 — approve-by-pairing-code

**Create:**
- `plan:internal/peercli#approvePending` -> `func approvePending(out io.Writer, d deps, dirs peerengine.Dirs, machine, peer string, hubs []string, slots int) int`
- `plan:internal/peercli#approvalText` -> `func approvalText(code string, offer peerengine.Offer, hubs []string, slots int, pins bool) string`
- `plan:internal/peercli#terminalConfirm` -> `func terminalConfirm(text string) (bool, error)`
- `plan:internal/peercli#stdioIsTerminal` -> `func stdioIsTerminal(in, errOut *os.File) bool`
- `plan:internal/peercli#TestTheTerminalCheckTellsATerminalFromAPipe` -> `func TestTheTerminalCheckTellsATerminalFromAPipe(t *testing.T)`

**Edit:**
- `internal/peercli#deps`
- `internal/peercli#productionDeps`
- `internal/peercli#runApprove`
- `internal/peercli#newCommand`
- `internal/peercli#newHarness`
- `internal/peercli#TestPeerVerbs`
- `internal/peercli/doc.go`

**Uses:**
- `plan:lymnet/peerengine#PendingOffers`
- `plan:lymnet/peerengine#RecordPending`
- `plan:lymnet/peerengine#PairingCode`
- `plan:lymnet/peerengine#PendingOffer.Digest`
- `plan:lymnet/peerengine#BuildOffer`
- `plan:lymnet/peerengine#ErrTwoPendingOffers`
- `lymnet/peerengine#Approve`
- `internal/peercli#refuseGrant`
- `internal/testkit/ptykit#Open`

**After:**
- `2-offer-public-data`
- `3-pairing-code`
- `5-approve-from-pending`
- `7-hub-facts-reader`
- `8-offer-exchange`

**Intent:** D13's verb: `lym peer approve <machine>` with no `--offer` approves the pending offer by one yes on a terminal after showing the pairing code.

`runApprove` keeps its tent and strand refusals and its slot check; with no `--offer`, when the record holds no approved peer of that name or a pending offer of it exists, it goes to `approvePending`; a re-approval of an approved peer with no pending offer keeps today's hubs-and-slots change.
Discovery records no pending offer for an approved peer whose key, hubs and packages the record already holds or the operator declined (card 8), so changing an approved peer's `--hubs` or `--slots` keeps needing no terminal; only a new key, a hub added later or a package a hub added later asks for the yes.
`approvePending`:
refuses when `d.terminal` reports no terminal, naming the way forward: run the verb in a terminal, or `--offer` with a `lym peer offer` token from the other machine;
reads `PendingOffers` for the machine: none is refused naming `lym peer start` on both machines, or `--offer`; two is refused with `ErrTwoPendingOffers`' way forward before anything is shown;
builds this machine's own offer for the peer with `BuildOffer` and the code with `PairingCode`;
a `PairingCode` refusal, the two offers naming different release keys, is refused naming `lym machine release trust` on the machine that trusts the other key and then a fresh `lym peer offer <this machine>` token from the other machine as `--offer`, since the pending offer keeps its key until the next exchange;
takes the hubs from `--hubs` when given, and otherwise the offer's hubs less those the peer's `Declined` lists with unchanged packages, so a hub the operator declined is not accepted by the next plain yes; `--hubs` stays the way to accept a declined one; each hub carries the packages the offer names;
shows through `d.confirm` the text `approvalText` makes: the pairing code, each hub by origin with its packages, which include the libraries its toolchains load (cards 2 and 7), so the yes covers everything the peer setup script installs, the slot cap and, when this machine trusts no release key and the offer names one, that key with the sentence that the same yes pins it; and asks for one yes.
Any answer but `y` or `yes` is a refusal that changes nothing.
On a yes it calls `Approve` with `Pending` and the shown offer's `PendingOffer.Digest` as `PendingDigest`, so an offer replaced since the code was shown, whatever its key, is refused; an offered hub the operator left out with `--hubs` is recorded as declined by `Approve` (card 5).
After `Approve` it calls `peerengine.SyncLinkLine(dirs, peer)` with `runApprove`'s `linkLineRefusal` handling and adds `farmUserNote` on a farm-user machine, as `runApprove` does, and reports as today with `pairing_code`, `pinned_release_key` when it pinned, and, when neither machine trusts a key, a `release_note` that no release travels between the two until both trust one key, which `lym machine release trust` or a new approval after one side has made a key gives.
`--offer <token>` keeps the manual path and asks no question, with its `--hubs` and `--slots` meaning; on a machine that trusts no key it pins the token's key as card 5's `Approve` does, which its result names.
A hub added later on the other machine reaches this machine as a new pending offer and asks for its own approval the same way.

`deps` gains `terminal func() bool` and `confirm func(text string) (bool, error)`; `productionDeps` wires `terminal` to `stdioIsTerminal(os.Stdin, os.Stderr)`, true when both are terminals through `golang.org/x/term`, and `confirm` to `terminalConfirm`, which writes the text and `Approve? [y/N] ` to stderr and reads one line from stdin.
`newCommand`'s approve `Long` and example name the form without `--offer`, the pairing code and the one yes.

Bound: only the operator's yes at a terminal approves from a pending offer; the strand and tent refusals stay, so no agent answers the question.

Tests:
`TestTheTerminalCheckTellsATerminalFromAPipe`, tier0, Linux, about 0.05 s: `stdioIsTerminal` over both ends' terminal end from `ptykit.Open` is true, and over an `os.Pipe` end in either place is false, so the check behind the refusal an agent's process meets is the real one.
`TestPeerVerbs`, tier0, about 0.3 s more: `newHarness` sets `terminal` true and a `confirm` that records its text and answers yes.
Rows, each seeding the pending offer with `RecordPending` from a second harness's `BuildOffer`:
with a yes, the approval records the offer's hubs with their packages, an own-user offer approved from the store leaves the relay key line in the harness's authorized keys file, the confirm text holds each hub's origin and packages and a code of 26 characters in groups of four, and the envelope's `pairing_code` is that code;
both machines approve each other from their pending offers, and the two confirm texts show the same code;
on a machine trusting no key, a harness whose release key file the test removes from its credential directory, the text names the peer's key and the yes pins it, and the second machine, which trusted that key, shows the same code;
a `no` answer leaves the record and the store unchanged; no terminal is refused naming `--offer`, with the record unchanged; two pending offers are refused naming `--offer` with no question asked;
the strand and tent table gains `approve septim` with no `--hubs`, refused before any question.
The existing offer-then-approve row with `--offer` gains the approval back, each machine approving the other's token with no peer service, and both lists name the other approved here, D17's criterion that the token flow still links two machines;
`approve --offer` with the token of a harness whose live hub names the peer, the packages `git` and `libssl-dev` and a farm language whose row names no `SystemPackages` records those packages with the hub.

`doc.go` describes the approval from a pending offer, its question and its refusals.

**ImpactSummary:** approve gains the pending path and two seams; the `--offer` path and every other verb are unchanged; only TestPeerVerbs and the terminal check's test drive the seams.
