# Card 5 — farmwire-peer-fields

**Edit:**
- `internal/farmwire#Pairing`
- `internal/farmwire#QueueReport`
- `internal/farmwire#ProtocolVersion`
- `internal/farmwire_test#TestDecodePairing`
- `internal/farmwire/doc.go`

**Intent:**
D4's wire changes.
`Pairing` gains `Peer string` (`peer,omitempty`), the sender machine's name as the server's policy names it, and `Origin string` (`origin,omitempty`), the hub's origin repository.
Both are optional to `DecodePairing` and `checkPairing`, unchanged, so a server of this build still decodes a pairing an earlier build stored and can drop it (card 7); `HandshakeVersion` stays, since an earlier server ignores the new fields.
`QueueReport` gains `Refusal string` (`refusal,omitempty`): why the server takes no new lease of this connection's peer and hub, apart from `Slots` and `Hold`; its `Slots` comment says it is the slots this connection's peer can take now.
`ProtocolVersion` goes from 14 to 15, so a listener of this build gives no run to a farm server of an earlier build, which would serve with no policy; the listener's existing down reason names `lym gate farm pair`, whose start hands that farm this build.
Tests that compare against `ProtocolVersion` read the constant, so none changes.
`doc.go`'s queue report paragraph adds the refusal and that the slot count is the slots the peer can take.

`TestDecodePairing` gains a row: a pairing naming its peer and origin decodes them; its existing rows already decode pairings naming neither.
Its `FieldNames` rows gain `peer,omitempty` and `origin,omitempty` for `Pairing` and `refusal,omitempty` for `QueueReport`.
The row adds well under a second to one tier0 run.

**ImpactSummary:** additive JSON fields with omitempty and a protocol bump; every existing reader keeps decoding, and a mixed-build farm is given no run until re-paired.
