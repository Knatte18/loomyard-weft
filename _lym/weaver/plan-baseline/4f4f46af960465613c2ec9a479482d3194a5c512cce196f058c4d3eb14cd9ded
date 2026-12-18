# Card 3 — pairing-code

**Create:**
- `plan:lymnet/peerengine#PairingCode` -> `func PairingCode(a, b Offer) (string, error)`
- `plan:lymnet/peerengine#pairingCodeChars` -> `const pairingCodeChars = 26`
- `plan:lymnet/peerengine#pairingCodeGroup` -> `const pairingCodeGroup = 4`
- `plan:lymnet/peerengine_test#TestBothMachinesDeriveTheSamePairingCode` -> `func TestBothMachinesDeriveTheSamePairingCode(t *testing.T)`

**Edit:**
- `lymnet/peerengine/doc.go`

**Uses:**
- `plan:lymnet/peerengine#BuildOffer`
- `lymnet/peerengine_test#machineDirs`

**After:**
- `2-offer-public-data`

**Intent:** D13's pairing code: both machines show the same code for one approval, derived from both machines' offers.

`PairingCode(a, b)` takes this machine's offer for the peer and the peer's offer for this machine, in either order.
The release key both trust once approved is the one key the offers name: either offer's key when only one names one, the shared key when both name the same, and none when neither names one.
Two offers naming different release keys return an error naming `lym machine release trust` on the machine that trusts the other key, the refusal an approval gives there (card 5).
The hashed text is, for each offer in the order of its public key's authorized-keys text compared as bytes, a line `<machine>` and a line `<public key>`, then the line `release <key>` or `release` with no key, each line ending in `\n`.
The code is the first `pairingCodeChars` characters, 130 bits, of the standard base32 encoding without padding of the text's SHA-256, written in groups of `pairingCodeGroup` separated by single spaces: six groups of four and one of two.
So the first yes, which pins the peer's key on a machine that trusted none, leaves the code the second machine shows unchanged: both codes already took that key.

Test, tier0, about 0.05 s: `TestBothMachinesDeriveTheSamePairingCode` builds both offers with `BuildOffer` over `machineDirs` machines, then wants:
`PairingCode(a, b)` equal to `PairingCode(b, a)`;
the code of a fixed pair of offers, built from literal names, keys and release key in the test, equal to a literal expected code, worked out once with `sha256sum` and `base32` over the hashed text the test writes out beside it;
a code made after the second machine's key is replaced differing from the first;
the code of a pair where only one offer names the key equal to that of the pair where both name it, which is the pin by the first yes;
and two offers naming different release keys refused, naming `lym machine release trust`.

`doc.go` says how the pairing code is derived and why a pin leaves it unchanged.

**ImpactSummary:** A new exported PairingCode and its two constants in peerengine, with no production caller yet; no existing symbol changes beyond the package doc.
