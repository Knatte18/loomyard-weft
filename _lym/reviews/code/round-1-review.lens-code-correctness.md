```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff. For each function and branch I ran one concrete case against the code in context.

## Findings

1. **MEDIUM, design, `lymnet/peerservice/link.go` `link`/`approvesPeer` (lines ~462-512)**
   - **Summary:** A link opens on a machine name and public key the peer claims in its offer. The frames are keyed with the public `discoveryToken` (exchange.go:44), so nothing proves the peer holds the private key of the approved entry.
   - **Evidence:** In a WSL distribution any tailnet member the port proxy lets in is admitted (discovery.go `admits`). Any host of the operator's own user is admitted off WSL. Either can claim an approved peer's name and public key, get `Linked: true` recorded, receive pushed releases and send fresh offers. D12 says a link stays open only between approved peers, and the code establishes that by claim only.
   - **Fix (decision):** Either accept this as inside the same-user trust bound and say so in `PATTERN-peer-join` and `doc.go`, or build a proof of key possession into the link step.

2. **LOW, design, `lymnet/tailnet/status.go` `Status.Discovers` / `ownUntagged`**
   - **Summary:** If `UserID` is absent or 0 in both Self and a peer, they compare equal. `Dials` and `Admits` then treat every untagged peer as the operator's own user, which fails open.
   - **Evidence:** I ran a status where the field is missing; the contract test only checks that the field exists in the real output.
   - **Fix:** Make `Discovers()` require `Self.UserID != 0`, and have `ownUntagged` refuse `UserID == 0`. Add a tier0 row.

3. **LOW, design, `lymnet/peerservice/discovery.go` `refresh` (~lines 232-236)**
   - **Summary:** A failed status read other than `ErrNoTailscale` returns `statusRetry` and leaves the old status, listeners and links in place.
   - **Evidence:** A peer that left the tailnet stays admitted, and its link stays open, for as long as reads keep failing. D12 re-reads on failure but does not say what holds meanwhile.
   - **Fix:** Either close links and clear the admit status after N consecutive failed reads, or document that the last good status stands.

4. **LOW, consistency, `lymnet/peerengine/offer.go:106` `packageNamePattern` against `internal/langtable/machine.go` `debianPackagePattern`**
   - **Summary:** The first requires at least 2 characters and the second accepts 1. A one-character package name passes `langtable.IsDebianPackageName` but `BuildOffer` and `ReadOffer` refuse it.
   - **Fix:** Use one pattern in both places.

5. **LOW, design, `lymnet/peerengine/offer.go` `BuildOffer` via `checkPackages`**
   - **Summary:** One hub with an invalid package name makes `BuildOffer` fail for every hub and every peer. Each discovery exchange then fails ("build this machine's offer") and `lym peer offer` is refused.
   - **Evidence:** This is inconsistent with `hubFactsReader`, which leaves a broken hub out so it hides no other.
   - **Fix:** Skip the offending hub in `Discovery.ownOffer` with a warning, and keep the refusal for `lym peer offer`.

6. **LOW, design, `lymnet/peerengine/pending.go` `DiscoveryKey` against `MakeOffer`/`unmarkKey`**
   - **Summary:** `MakeOffer` creates the key outside the pending lock and unmarks it afterwards. Between the two, a discovery exchange can see the key missing, then find it created, and still append a mark.
   - **Evidence:** If `unmarkKey` already ran, the key of a handed-out token stays marked and the 256 cap can later remove it. The window is small.
   - **Fix:** Have `MakeOffer` create the key and unmark under the pending lock.

7. **LOW, design, `lymnet/peerengine/offer.go` `ReadOffer`**
   - **Summary:** The number of hubs and packages and the length of each package name are bounded only by the frame cap.
   - **Evidence:** A received offer can hold a very large hub list, and 64 of them are kept in `pending.json`, which is rewritten on every exchange. The focus asked for every field to be bounded.
   - **Fix:** Cap the hub count, the packages per hub and the name length in `ReadOffer`.

## Cases that came out correct

- `RecordPending`: all four paths give the specified result.
  - Replace of the same machine and key.
  - Own-address cap evicts that address's oldest offer.
  - Full store with a new address returns `ErrPendingFull`.
  - Shared source evicts index 0.
  - The stale `oldestOfSource` index is unreachable after the cap delete.
- `PairingCode`: the same code results with one-sided, both-sided and no release key, and it differs when a key is replaced. It errors on two different keys.
- `Approve` from pending: digest mismatch, two offers and no offer all refuse. The pin happens only when no key is trusted, and the failure join returns the record.
- `approvePending`: the revoked-hub display matches what `Approve` records.
- `link` replace rule: it keeps the connection dialled by the machine whose name sorts first, and `dropLink` is skipped when a replacement took over.
- `Run` installed path (frames lock, cancel, `ErrInstalled`) → `runDiscovery` → `syscall.Exec` with args correct.
- `tailnet` `Dials`, `Admits` and the tag cases are correct.
- `OfferLogin`, `runOffer` WSL hostless branch, `readPeerOffer` with `WithHost`, `needsApproval` / `hubAnswered`, `joinLacks` / `joinApprovals`, `spoolPart` and `frameRate.admit` are correct.

I made no tool calls and created no throwaway repositories.
