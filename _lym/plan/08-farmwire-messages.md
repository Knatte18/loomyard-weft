# Card 8 — farmwire-messages

**Create:**
- `internal/farmwire/doc.go`
- `internal/farmwire/testmain_test.go`
- `plan:internal/farmwire#Role` -> `type Role string`
- `plan:internal/farmwire#RoleFarm` -> `const RoleFarm Role = "farm"`
- `plan:internal/farmwire#RoleCaller` -> `const RoleCaller Role = "caller"`
- `plan:internal/farmwire#ProtocolVersion` -> `const ProtocolVersion = 1`
- `plan:internal/farmwire#HandshakeVersion` -> `const HandshakeVersion = 1`
- `plan:internal/farmwire#MaxChunkBytes` -> `const MaxChunkBytes = 32 << 10`
- `plan:internal/farmwire#ChallengeBytes` -> `const ChallengeBytes = 32`
- `plan:internal/farmwire#NewChallenge` -> `func NewChallenge(random io.Reader) ([]byte, error)`
- `plan:internal/farmwire#Proof` -> `func Proof(token []byte, role Role, farmChallenge, callerChallenge []byte) []byte`
- `plan:internal/farmwire#SessionKeys` -> `func SessionKeys(token, farmChallenge, callerChallenge []byte) (farmToCaller, callerToFarm []byte)`
- `plan:internal/farmwire#FrameType` -> `type FrameType byte`
- `plan:internal/farmwire#FrameHello` -> `const FrameHello FrameType = 1`
- `plan:internal/farmwire#FrameCandidates` -> `const FrameCandidates FrameType = 2`
- `plan:internal/farmwire#FrameHeartbeat` -> `const FrameHeartbeat FrameType = 3`
- `plan:internal/farmwire#FrameUpdateRequest` -> `const FrameUpdateRequest FrameType = 4`
- `plan:internal/farmwire#FrameUpdateChunk` -> `const FrameUpdateChunk FrameType = 5`
- `plan:internal/farmwire#FrameRunData` -> `const FrameRunData FrameType = 6`
- `plan:internal/farmwire#FrameRunEnd` -> `const FrameRunEnd FrameType = 7`
- `plan:internal/farmwire#Hello` -> `type Hello struct`
- `plan:internal/farmwire#Candidates` -> `type Candidates struct`
- `plan:internal/farmwire#UpdateRequest` -> `type UpdateRequest struct`
- `plan:internal/farmwire#UpdateChunk` -> `type UpdateChunk struct`
- `plan:internal/farmwire#Pairing` -> `type Pairing struct`
- `plan:internal/farmwire#DecodePairing` -> `func DecodePairing(r io.Reader) (Pairing, error)`
- `plan:internal/farmwire#Handoff` -> `type Handoff struct`
- `plan:internal/farmwire#TestProof` -> `func TestProof(t *testing.T)`
- `plan:internal/farmwire#TestDecodePairing` -> `func TestDecodePairing(t *testing.T)`

**Intent:** Create `internal/farmwire` (new), standard library only (D1), with the frozen part of D7's handshake and D5's proofs.
`Proof` is HMAC-SHA256 under the token over the prover's role label followed by the farm's challenge and the caller's challenge, so a reflected challenge yields a proof of the wrong role (D5).
`SessionKeys` derives two keys from the token and both challenges, one per direction, each HMAC-SHA256 under the token over a direction label and both challenges.
`NewChallenge` reads `ChallengeBytes` from random, which production passes as `crypto/rand.Reader`.
The frozen messages travel as JSON frame bodies whose field names are fixed:
`Hello` is the farm's first frame after the proofs, holding the build id (the SHA-256 of its own `lymfarm` binary), `ProtocolVersion`, its slot count (D6) and its machine name;
`Candidates` is the caller's address list, sent on every connect (D2);
`UpdateRequest` names a SHA-256 and `UpdateChunk` carries one piece of that binary of at most `MaxChunkBytes`, 32 KiB, with its offset and a last flag;
the piece is base64 in the JSON body, so a full chunk with its field names and offset encodes to under 44 KiB, within the frame cap of the next card.
`Handoff` is D2's message to a running server, holding the handshake version and the `Pairing`.
`Pairing` holds the hub's short name, the token in hex, the server binary's SHA-256, the handshake version, the install directory and the candidate addresses.
The handshake version is `HandshakeVersion`, the version of the frozen part, which `Pairing` and `Handoff` carry;
`Hello` carries `ProtocolVersion` alone, so a protocol bump leaves every stored pairing and every handoff decodable.
`DecodePairing` is its sole parser: it refuses a missing or non-positive version, a token that is not 64 hex digits, a SHA-256 that is not 64 hex digits, an empty hub or install directory, an install directory that is not absolute and an empty candidate list, each naming the field.
It returns any other version for its caller to act on; under D2 that caller is the server, which drains on another handshake version in farm-pair-bootstrap.
The provisioning facts of D8 are not part of these messages; they travel after the frozen part in a later part.
The frame header and the MAC come in the next card.
`doc.go` states the package, the role labels, the proof and key derivation, the frozen messages and the rule that their shape never changes in a later build.
`testmain_test.go` is a support file, `untagged`, whose `TestMain` calls `tmuxkit.Main`.

Tests, both tier0:
`TestProof` pins that both ends' proofs verify with one token and two challenges, that a proof under another token differs, that the farm's and the caller's proofs over the same challenges differ so a reflected proof fails, that the two session keys differ from each other and from the token, and the exact hex of one proof and one key pair for fixed inputs, since another build must compute the same.
`TestDecodePairing` has one row per refusal above, a row whose version is above `HandshakeVersion` and decodes with that version, and a valid row whose decoded fields equal the input, plus the exact JSON field names of `Pairing`, `Hello`, `Candidates`, `UpdateRequest`, `UpdateChunk` and `Handoff`, which a later build reads.
They add under 0.1 s to one tier0 run.
