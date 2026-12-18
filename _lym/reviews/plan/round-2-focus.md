---
round: 2
focus:
  - "Cards 4, 5 and 11 (pending store, approve-from-pending, approve by pairing code): read how `takePending` selects the offer an approval acts on, and how `RecordPending` replaces an offer of the same machine and public key. Settle whether an approval can record hubs, packages, SSH destination or a pinned release key from an offer other than the one the operator was shown."
  - "Cards 5, 6, 8 and 11: trace a package added to an already accepted hub, and a `--hubs` subset that leaves an offered hub out, through `needsApproval`, `RecordPending`, `Approve` and the root step. Settle whether each reaches the record, and whether a later approval of the same peer needs a new terminal yes."
  - "Cards 8, 9 and 10: read how a link, once open, re-exchanges offers and release facts at each recheck and each `Kick`. Settle whether a hub or release added after the link opened reaches the peer, whether a revoke or key change closes the link, and how many links a pair can hold at once."
  - "Cards 2 and 8: read every path by which an offer is made, namely `lym peer offer` and the discovery exchange, and settle that each fills the hubs and packages the approval records. Read how a hello name relates to the offer's `Machine`, and what files each name leaves in the credential directory."
  - "Cards 5 and 2: follow package names from every entry (token, pending store, record) to the root step script, and settle which entries are checked with the package-name pattern before reaching it."
  - "Card 10's tier1 test: read what the production peer-service mode sets from the real machine (farm user, policy file, WSL detection, tailscale read) and settle whether the test flags isolate the test from them."
---

The focus lists where to look and what to settle.
