```yaml
lens: way-forward
outcome: reported
```

Lens: way-forward. For each refusal, stop and recovery step the plan adds, I checked whether the next step it names can succeed from the state the refusal leaves.

**Findings**

1. BLOCKING, card 9 against card 8: the restart after an install cannot be reached.
   - Card 8 has `RunPeerService` run `Discovery.Run`, log any discovery error once per episode and "never end the sync".
   - Card 9 has `Run` return `ErrInstalled` and `runPeerServiceMode` exec the installed `lym` "on `ErrInstalled`".
   - Card 9's Edit list lacks `lymnet/farmserve#RunPeerService`, so `ErrInstalled` is swallowed as a logged discovery error. The service never restarts on the installed release, and D16's "restarts on it once idle" is not shipped.
   - Evidence: card 8 Intent ("a discovery error is logged once per episode through `netlog` and never ends the sync"); card 9 Intent ("on `ErrInstalled` replaces its process"); card 9 Edit list.

2. BLOCKING, card 12 and the overview's "PATTERN headroom" decision: the stop names a next step that no card or record carries.
   - The overview says the fenced `PATTERN-peer-join` line grows `PATTERN.md` past the headroom line (15,522 bytes now against 15,564). Its way forward is a `changes` decision the parent records, "which card 12 then carries before its own line".
   - No such decision is in the record, and card 12 fences no shortened entry. As written, card 12 fails `pattern-card-headroom` and `pattern-headroom`.
   - Evidence: `00-overview.md` "Decision: PATTERN headroom"; card 12 fenced block; `PATTERN.md` is 15,522 bytes (`wc -c`).

3. BLOCKING, card 7 (outside my lens, noted): the dialler cannot build the offer it sends first.
   - An offer's `PublicKey` is this machine's key for the named peer, from `ensurePeerKey(dirs, peer)` (`lymnet/peerengine/offer.go`, `MakeOffer` and `ensurePeerKey`), and `ownOffer(peer, host)` needs the peer's name.
   - Card 7 has the dialler send its offer "before it knows the answerer's name", with its key made only "once the answer names the machine". card 1's `tailnet.Node` carries no host name either.
   - So the first frame cannot hold a valid per-peer key, and the answerer's `RecordPending` would record a key the dialler never made for it.
   - Evidence: card 7 Intent ("The dialler sends its offer before it knows the answerer's name"); card 1 `Node` fields.

4. MEDIUM, card 8: a discovery that returns an error is never restarted.
   - `RunPeerService` logs the error and keeps only the sync running. No step reruns `Discovery.Run`, for example after a bind failure, so the machine stops discovering until a process restart that nothing triggers.
   - Evidence: card 8 Intent.

5. MEDIUM, card 9: a refused release is re-sent on every new link.
   - `PeerLink` carries only `ReleaseRunning`, not the receiver's refused serial, which the farm listener checks through `hello.ReleaseRefused` (`lymnet/farmlisten/update.go`, `(*hub).report`).
   - After a failed probe recorded as refused, or a release under an untrusted key, the holder pushes the whole `lym` again on each link reopen, every minute after a link ends. Nothing ever stops it.
   - Evidence: card 9 `PeerLink{Approves, ReleaseRunning}`; the release lookup's note on `report`'s `ReleaseRefused` check.

6. MEDIUM, card 2: a bad package name gives a way forward that cannot succeed.
   - `ReadOffer` refuses a hub whose package `packageNamePattern` rejects, with `ReadOffer`'s way forward: "run a fresh `lym peer offer <machine>`".
   - A fresh offer carries the same `gate.farm.packages`, so it fails again. The fix is that hub's config on the offering machine, which no message names.
   - Over discovery, the same bad value drops every exchange from that machine, since `BuildOffer` does not check packages at the source.
   - Evidence: card 2 Intent; the `ReadOffer` way-forward constant in `lymnet/peerengine/offer.go`.

7. MEDIUM, card 11: `joinLacks` lacks the input to choose its way forward.
   - It must name the token flow in place of `lym peer start` there "when this machine or it cannot discover: no tailscale, a tagged node, or two WSL distributions".
   - Its inputs are the record, the pending offers, the meetings and the peer: no tailnet status, no WSL state of either side, nothing about the other machine. It cannot tell these cases apart.
   - Evidence: card 11 `joinLacks` declaration head and Intent.

8. LOW, cards 5 and 10: a failed pin cannot be recovered by running approve again.
   - `pinWhenTrustingNone` pins after the record's update succeeded, and the approved pending offer is removed from the store.
   - A rerun of `lym peer approve <machine>` then finds an approved peer with no pending offer and takes the hubs-and-slots path, which pins nothing. Only once the next exchange records a fresh pending offer would a rerun take the pending path and pin again.
   - The refusal should name `lym machine release trust <machine> <key>`; the card states no wording.
   - Evidence: card 5 Intent (the pin after the update; the store removal); card 10 routing in `runApprove`.

9. LOW, cards 4 and 7: `ErrPendingFull` has no stated way forward.
   - D12's bound names the token flow, `lym peer offer --ssh` with `lym peer approve --offer`, as the way past a full store. Card 4 gives the error no text, and card 7 does not say whether the exchange still answers or what it logs.
   - Evidence: card 4 `ErrPendingFull`; card 7 Intent.

10. LOW, cards 3 and 10: the release-key mismatch names a step whose effect arrives late.
    - `PairingCode` refuses offers naming different keys, naming `lym machine release trust`. After that, the pending offer here still holds the old key until the next exchange, up to a minute, and only when the other side dials.
    - An immediate rerun is refused again, and the message names neither the wait nor a fresh `--offer` token.
    - Evidence: card 3 Intent; card 10 does not say how `approvePending` surfaces the `PairingCode` error.

11. LOW, card 7: a machine that runs no discovery logs no way forward.
    - A tagged self, or a machine with `ErrNoTailscale`, is logged "once per episode" with no stated way forward. D12 and D17 name the token flow.
    - Evidence: card 7 Intent.

12. LOW, card 10: changing an approved peer's hubs or slots now needs a terminal and a yes.
    - Discovery re-records an approved peer's offer as pending at every exchange; no card excludes a same-key offer of an approved peer.
    - So `runApprove` routes `lym peer approve X --slots n` to `approvePending`, where today's path needed no terminal. This change is unstated.
    - Evidence: card 10 routing; cards 4 and 7 record every exchanged offer.

**Per refusal: next step, progresses or not**

| Card | Refusal | Next step | Progresses? |
|---|---|---|---|
| 2 | `OfferLogin` with no port | `lym peer start` | yes |
| 2 | hostless token | `lym peer offer --ssh` there | yes |
| 2 | bad package | fresh offer | no (finding 6) |
| 3 | key mismatch | trust | late (finding 10) |
| 4 | `ErrPendingFull` | none | no (finding 9) |
| 5 | no pending offer | `--offer` | yes |
| 5 | two pending offers | `--offer` | yes |
| 5 | `PendingKey` mismatch | rerun | yes |
| 5 | failed pin | rerun | no (finding 8) |
| 7 | reader error | next exchange | yes |
| 7 | status failure | next recheck | yes |
| 7 | tagged self or no tailscale | none named | finding 11 |
| 8 | discovery error | none | no (finding 4) |
| 9 | link closed | approve on both, then next recheck | yes |
| 9 | refused install | none | repeats (finding 5) |
| 9 | `ErrInstalled` | exec | unreachable (finding 1) |
| 10 | no terminal | terminal or `--offer` | yes |
| 10 | `no` answer | none needed | yes |
| 11 | tent | shell outside the tent or the orch | yes |
| 11 | lacks named there | `lym peer start` | depends on undecidable input (finding 7) |
| 12 | headroom | parent decision | not carried (finding 2) |

Further tool calls: none.
