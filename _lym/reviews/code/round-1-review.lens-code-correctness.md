```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes with concrete inputs.

**Cases run**

- `runApprove`, `--slots 0` given: refused before anything else. Correct.
- `runApprove`, no terminal, `--hubs` given and `--slots` missing: the refusal names `--slots <count>` only. Correct.
- `runApprove`, no terminal, both flags given: refused with the bare "run the verb in a terminal". Correct per the decision, since every approve needs the yes.
- `runApprove`, `--slots 4` given and `d.liveHubs()` fails: `slotCapacity` runs anyway and the verb refuses with "pass --slots with the cap". That is wrong (finding 2).
- `subjectOf`, token given: `ReadOffer`; an error is returned as the refusal. Correct.
- `subjectOf`, two pending offers: refused. Correct.
- `subjectOf`, no pending offer and peer not in the record: refused, naming `lym peer start` and `--offer`. Correct.
- `subjectOf`, peer approved with no pending offer: the Offer is rebuilt from the record with `offered=false`, then `Approve` runs with `Token=""` and `Pending=false`. Correct: offered=false, it changes hubs and slots only, and does no revocation, no pin and no pending removal (`record.go` `Approve`).
- `subjectOf`, token whose machine differs from the peer name: `heldHubs` and `hubChoices` look up `offer.Machine`'s record entry, the hub and slot questions and the yes are all asked, and only then does `checkOffer` refuse inside `Approve` (finding 3).
- `PairingCode` on the change path: built from own `BuildOffer` and the record entry. Machine and PublicKey match what the peer used. The release key is taken from this machine's own offer, and the test pins that the code equals the first approval's. Correct for the cases the test covers.
- `admittedHubs`, `--hubs ""`: the slice is empty, so it refuses with noHub. Correct.
- `admittedHubs`, `--hubs " "`: becomes `[""]`, passes this check, and `cleanOrigins` refuses it after the yes. Low impact; earlier code did the same, so not raised.
- `hubChoices`, from an offer: candidates are the offer's hubs plus those accepted; the default is the undeclined ones plus those accepted. Correct.
- `hubChoices`, revoked (farm-user, new key): only the offer's hubs. If all were declined before, the default is empty, so an empty answer refuses with noHub. Correct.
- `hubChoices`, change of an approved peer: candidates are the accepted plus the declined hubs; the default is the accepted ones. Correct as a list. Picking a declined hub loses its packages (finding 1).
- `chosenHubs`: `""` gives the defaults; `"1,,2"` gives [1,2]; `"2 2"` is deduplicated; `"0"`, `"3"` and `"x"` are refused. Correct.
- `askedSlots`: `" 2 "` gives 2; `""` keeps the capacity; `"0"` and `"-1"` are refused. Correct.
- `slotCapacity`: hubs `{Slots 6}` and `{Slots 3, Retired 8}` give 8 from the retired source; hubs with no slots give the thread default; no live hub gives `DefaultSlots`. Correct.
- `terminalAsk` / `terminalConfirm`, closed stdin: the hub answer is `""` (defaults), the slot answer is `""` (capacity), and the confirm answer `""` is a no, so nothing changes. Correct. All three questions share one reader. Correct.
- `retiredFarmSlots`: `slots: 8` gives 8, warning once. A value that is not an integer, or below 1, gives 0 while the warning still says the count is offered (finding 4).
- `approvedResult`: `default_slots` is the capacity in every form. Consistent with the docs.
- `runVersion`: a `releaseDir` error lands in `release_error`; a missing manifest gives `release_note`; a held release gives `release_serial`. Correct.

**Findings**

1. **MEDIUM, design** — `internal/peercli/approve.go` `hubChoices` (change branch) together with `lymnet/peerengine/record.go` `Approve` (`!offered` branch).
   - On a change of an approved peer, the list now offers the peer's declined hubs. Choosing one admits it with no packages, because `Approve`'s change branch copies packages only from `peer.Hubs`.
   - `withDeclinedHubs` then deletes the declined entry, so the packages it held are lost for good.
   - The approval text shows "none" for that hub, since `hubPackages` reads only `offer.Hubs` (empty for a change) and `held` (accepted hubs only).
   - The approved package set then misses that hub's OS packages.
   - Evidence: `approve.go` `hubChoices`, the `record.Peers[index].Declined` loop; `record.go` `Approve`, the else-branch package copy from `peer.Hubs` only; `approve.go` `hubPackages`.
2. **LOW, design** — `internal/peercli/approve.go` `runApprove`.
   - `slotCapacity(d)` runs even when `--slots` is given. A `liveHubs` read error then refuses an approval that needs no capacity, with the way forward "pass --slots with the cap", which the operator has already done.
   - Evidence: `approve.go` lines 385–388 of the diff (`capacity, source, err := slotCapacity(d)` before the `!request.slotsGiven` check).
3. **LOW, design** — `internal/peercli/approve.go` `subjectOf` / `runApprove`.
   - A token from a machine other than the named peer is not refused until `Approve`'s `checkOffer`, after every question and the yes.
   - Meanwhile `heldHubs` and `hubChoices` use the offering machine's record entry, so the list can show another peer's accepted hubs, and the text says "Approve machine <offer.Machine>".
   - Nothing is written, but the operator answers for the wrong peer.
   - Evidence: `approve.go` `subjectOf` token branch returns without checking `offer.Machine`; `record.go` `checkOffer` `offer.Machine != approval.Peer`.
4. **NIT, design** — `internal/gateslot/config.go` `retiredFarmSlots`.
   - When the machine file's `farm.slots` is not an integer or is below 1, the warning still says "only an approval with no --slots offers this count", but the function returns 0 and approve falls through to `gate.slots`.
   - Evidence: `config.go`, the warn before the `Decode(&count)` / `count < 1` check.

Tool calls:
1. Read `approve.go` `hubPackages` and the rest of `approvalText`, plus `peerengine` `cleanOrigins`. The manifest held neither `hubPackages`' body nor `cleanOrigins`, and finding 1 and the `--hubs " "` case both rest on them.

No throwaway repository was created.
