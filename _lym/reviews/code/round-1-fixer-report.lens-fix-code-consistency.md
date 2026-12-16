```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked the change set for agreement with its sibling docs, help text, callers and tests.

**Sets left unchecked** (6-call cap reached):
- F14: the hub view templates and `overview.md` wording for farm slots.
- F3: the `lym peer serve` help and docs on own-user mode, beyond `peerengine` comments.
- F16: other docs that show `lym peer offer --ssh`.

**Findings**

1. **MEDIUM** — F2 and F9 changed `pair`, but `internal/gatecli/farmdoc.go:15-20` still describes the old behaviour.
   - "Only a hub with no approved peer takes the destination the farm machine's record names" omits that the hub must also list no `gate.farm.peers`.
   - "While the hub's peer choice is barred, pair still writes its keys and the setup script" is now false when `gate.farm.ssh` is empty: `pair.go` refuses with `peerCause` and writes nothing.
   - Nothing says an `--ssh` other than the chosen peer's destination starts no server.

2. **MEDIUM** — F2's twins still promise the paired-machine fallback to any hub with no chosen peer.
   - `pair`'s long help (`internal/gatecli/pair.go:92-93`): "takes the destination of its chosen peer, or else of the one farm machine this machine is paired with".
   - `internal/gatecli/doc.go:400`: "A hub that names no farm machine takes its chosen peer, or else the one this machine is paired with."
   - `docs/gate-farm.md:112` ("A hub with no approved peer takes …") omits the empty-`gate.farm.peers` condition.

3. **MEDIUM** — F13 was fixed in `gate-farm.md` only. These still say the listener keeps its SSH session to `gate.farm.ssh`, though the chosen peer's destination replaces it:
   - `internal/gatecli/farmdoc.go:152`
   - `internal/gateslot/doc.go:144`
   - `internal/gateslot/template.yaml:91`

4. **MEDIUM** — F1's listener behaviour is missing from the listen and drain contracts.
   - `internal/gatecli/farmdoc.go:137-138` says it holds any one farm that proves the token and refuses only a second one. It now also closes a farm that is not the chosen peer's.
   - The drain list at `farmdoc.go:163-167` omits "another peer is chosen" (`DrainPeerMoved`).

5. **LOW** — `lym gate farm start`'s long help (`internal/gatecli/farmssh.go`, "starts nothing while a farm is connected, unless that farm offers fewer slots") omits that a connected farm of another peer no longer blocks a start.

6. **LOW** — `internal/farmlisten/doc.go`, section "State record" (around lines 230-241), does not mention the new `Peer` and `Unchosen` fields or that a farm of another peer is turned away.

**Tool calls** (no throwaway repository created):
- grep for `start-<hub>` and own-user policy wording: my context had no tree-wide search for the F12 and F3 sets.
- grep for `gate.farm.ssh` mentions: `farmdoc.go`, `gatecli/doc.go` and the `gateslot` files were not in context.
- grep for slot and second-farm wording: needed the F14 and F1 twins outside the edited files.
- grep for hand-built records in tests and kits: needed to confirm F5's set.
- grep for `HubOriginURL`, `choosePeerFarm`, peer directory names and package docs: needed the caller sets for F23, F1 and F15.
- read of the `farmdoc.go` spans and `pair`'s long help: neither was in context.
