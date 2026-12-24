Fixed `TestDecodePairing/FieldNames` in `lymnet/farmwire` (commit `cd14c1e1f`).
The pinned field names now include `relay,omitempty` on `PeerVerdict` and `relayed,omitempty` on `PeerLink`,
the fields D18's relaying adds.

`lym gate test ./lymnet/farmwire` and `lym gate test --gate darn-write` passed.
No listed failure is left.
