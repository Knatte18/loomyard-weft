```yaml
lens: fix-claims
outcome: reported
```

Task: check through fix-claims that every claim the fix added or rewrote holds.

no findings

What I checked:
- **D3, line 97, and its exception for connections carrying signed releases alone.** This matches D3's Bound and D15. At HEAD, `lymnet/peerservice/exchange.go` has no key proof: `exchange` keys its frames with the public `discoveryToken`. A link to today's build therefore cannot carry a proof, and the exception is real.
- **D6, "except D15's release-only link".** The sentence covers two linked machines only, so D4's answer to an unproven caller does not contradict it.
- **`PATTERN-peer-join`, "or an old approval".** `needsApproval` in `exchange.go` compares an offer against peers the record already approves under their public key. Such keys exist today, and D3 and D15 keep them.
- **`PATTERN-peer-join`, length.** The new rule text is 278 characters by `wc -m`, under `MaxEntryTextChars = 280`.

Tool calls:
- Read `lymnet/peerservice/exchange.go` and the current `PATTERN-peer-join` line in `PATTERN.md`: my context held neither the code of today's exchange nor the entry's present wording.
- Searched `lymnet/peerservice` for JSON tags and `DisallowUnknownFields`: my context did not show whether that package decodes strictly. It has no strict decoding.

I created no throwaway repository.
