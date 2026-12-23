# Card 2 — Two peer services prove their keys and encrypt what follows

**Create:**
- `lymnet/farmwire/peerproof.go`
- `plan:lymnet/farmwire#PeerHandshake` -> `type PeerHandshake struct`
- `plan:lymnet/farmwire#DialPeer` -> `func DialPeer(ctx context.Context, conn net.Conn, own PeerHello, random io.Reader, timing Timing) (*PeerHandshake, error)`
- `plan:lymnet/farmwire#AcceptPeer` -> `func AcceptPeer(ctx context.Context, conn net.Conn, answer func(theirs PeerHello) (PeerHello, error), random io.Reader, timing Timing) (*PeerHandshake, error)`
- `plan:lymnet/farmwire#PeerHandshake.Prove` -> `func (h *PeerHandshake) Prove(identify func(claimed ed25519.PublicKey) (ed25519.PrivateKey, error)) (*Conn, ed25519.PublicKey, error)`
- `plan:lymnet/farmwire#PeerKey` -> `type PeerKey struct`
- `plan:lymnet/farmwire#PeerProof` -> `type PeerProof struct`
- `plan:lymnet/farmwire#PeerVerdict` -> `type PeerVerdict struct`
- `plan:lymnet/farmwire#FramePeerVerdict` -> `const FramePeerVerdict FrameType = 31`
- `plan:lymnet/peerengine#PeerPrivateKey` -> `func PeerPrivateKey(dirs Dirs, peer string) (ed25519.PrivateKey, error)`
- `plan:lymnet/peerengine#PeerKeyText` -> `func PeerKeyText(key ed25519.PublicKey) (string, error)`

**Edit:**
- `lymnet/farmwire#PeerHello`
- `lymnet/farmwire#Conn`
- `lymnet/farmwire#Conn.write`
- `lymnet/farmwire#Conn.read`
- `lymnet/farmwire_test#TestDecodePairing`
- `lymnet/farmwire/doc.go`
- `lymnet/peerengine/doc.go`
- `lymnet/peerservice/doc.go`
- `lymnet/peerservice#Discovery.exchange`
- `lymnet/peerservice_test#connect`
- `lymnet/peerservice_test#sayHello`
- `lymnet/peerservice_test#send`
- `lymnet/peerservice_test#TestDiscoveryBindsOnlyTheTailnetAddressesItReadAndAnswersOnlyItsOwnUser`
- `lymnet/peerservice_test#TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`
- `docs/gate-farm.md`

**Delete:**
- `lymnet/peerservice#discoveryToken`
- `lymnet/peerservice#DiscoveryToken`

**Intent:** The connection of two peer services proves both machines' keys and encrypts every later frame, as D3 asks.
Offers, pending offers and approvals stay as they are in this card.

The messages, in order, each a length-limited frame in clear text under a fixed protocol label of this handshake:

1. The dialling side sends `PeerHello` with its machine name, a fresh X25519 share and `Asking`.
2. The answering side sends `PeerHello` with its name, its share, its public key for the name it was told, and `ReleaseKey`.
   With `Asking` set the exchange ends here on both sides.
3. The dialling side sends `PeerKey`, the public key it uses toward this peer.
4. The answering side sends `PeerProof` with the public key it uses toward that claimed key, and its signature.
5. The dialling side sends `PeerProof` with its signature.

Each signature is Ed25519 over the fixed label, the signer's side, then both names as this connection states them,
both shares and both final public keys, each length-prefixed, with the dialling side's value first.
So a proof made for one connection fails on another, and a proof for one side fails for the other.
`Prove` calls `identify` once: on the dialling side with the key of message 2, on the answering side with the key of message 3.
It verifies the other side's signature before it returns, and returns the proved key.
The frame keys are HKDF-SHA256 over the X25519 secret with the hash of the signed text as salt, one key per direction.
Each frame then travels under AES-256-GCM with the frame's sequence number as nonce and its header as additional data.
`Conn` carries either this cipher or today's MAC: `Handshake` and every farm connection keep the MAC, and `Conn.write` and `Conn.read` choose by it.
A frame that does not open ends the connection, as a wrong MAC does today.
`farmwire` keeps to the standard library: `crypto/ecdh`, `crypto/hkdf`, `crypto/ed25519`, `crypto/aes` and `crypto/cipher`.
`PeerHello` keeps `Machine` and gains `Share`, `Asking`, `PublicKey` and `ReleaseKey`.
`TestDecodePairing` lists the new members of `PeerHello`,
and gains the `//lym:seam` lines and rows of `PeerKey`, `PeerProof` and `PeerVerdict`; it is `tier0` and gains no measurable time.
In this card no caller sets `Asking`; `AcceptPeer` returns for it, and the peer service closes the connection.

`Discovery.exchange` runs `DialPeer` or `AcceptPeer` with `peerengine.DiscoveryKey` for the key and `PeerPrivateKey` to sign.
Then each side sends one encrypted `PeerVerdict`, whose empty `Refusal` admits the other, and the offers follow as today.
An offer whose public key is not the proved one ends the exchange.
`PeerKeyText` gives a proved key in the text form the record holds, so the two compare as text.
A service of an earlier build fails this handshake, which D15 accepts.

The tests run in `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending`, a tier1 test, as three subtests in one table over two services:
a relay that passes every frame on leaves the two linked and sees no offer text in what it carried;
a relay that changes one byte of a frame after the proofs has the connection ended, and the link comes back only over a clean connection;
a recorded proof of one connection played into another is refused and records nothing.
The relay is a test `net.Conn` pair put between the two through `Discovery.Dial`.
The discovery test's helpers `connect`, `sayHello` and `send` play the other service through `DialPeer`;
that test is `tier0` and gains under 0.2 seconds.
The two `doc.go` files of `farmwire` and `peerservice`, and the Peers section of `docs/gate-farm.md`, describe the handshake once each;
`farmwire/doc.go` drops its sentence that the peer exchange is part of the frozen handshake.

What it lets through: any process whose connection the peer service admits learns this machine's name,
its public keys for the name and the key it claims, and the release key it trusts, and nothing else before a proof.

**ImpactSummary:** The wire format between two peer services changes, so services of two builds no longer talk; every farm connection keeps its MAC.

**Commit:** 2: prove both keys and encrypt the link of two peer services
