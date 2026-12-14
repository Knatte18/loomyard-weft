---
format: 5
approved: true
language: go
---

# Plan: sign a release at a production deploy and install a verified release on a receiving machine

A production deploy on a machine that holds a release key links `lym` statically, signs a release of its `lym`, `lymfarm` and `ly` plugin, writes it into a release directory, and restarts each farm-on hub's listener on the new binary.
A receiving machine pins the signer's key with `lym machine release trust`; its farm listener records the farm's Hello serials and its own binary identity, and installs a release the farm offers when it verifies against the pin, after the new `lym` passes `lym quarry probe` on this machine.
The farm's side, its Hello serials and the offer itself, is farm-release-swap's; until it lands the listener keeps today's update path.

## Card Index

1 — release-dir-names — name the release directory, pin file, refused-serial record, install lock and key file in lymdirs
2 — release-manifest — start internal/lymrelease with the manifest, signature, tree hash, serial and release directory
3 — release-keys — add the release key, the pin, the trusted-key rule and the refused-serial record
4 — plugin-mirror — move the plugin mirror into lymrelease and add the plugin tar and the verified-release check
5 — machine-release-verbs — add lym machine release key and trust
6 — quarry-probe — add lym quarry probe, which prints the build's commit after a tree-sitter parse
7 — release-frames — add the Hello's release serials and the offer, fetch and chunk frames
8 — release-install — add the install condition and the five-step install under a machine-wide lock
9 — listener-release — record Hello serials and binary identity in the listener, and install an offered release
10 — replacing-start — add the replacing start of a hub's listener and wire the release route into the listener
11 — static-lym-build — link the production lym statically
12 — signed-deploy — sign and write a release at a production deploy and start each hub's listener through the replacing start

## Shared Decisions

### Decision: one release package

- **Decision:** the manifest, signing, verifying, the key and pin, the plugin mirror and the install live in `internal/lymrelease`, which imports no `internal/farmwire` and no `internal/quarrycli`.
- **Rationale:** `tools/deploy`, the listener and later the farm call one package (D1); keeping farmwire out leaves `TestFarmRunRoute`'s route list as it is, and keeping quarrycli out keeps tree-sitter out of every importer's link.
- **Applies to:** cards 2–4, 6, 8

### Decision: the binary identity is a SHA-256

- **Decision:** the listener records the SHA-256 of the `lym` file it runs, and the replacing start compares it with the SHA-256 of the installed `lym`.
- **Rationale:** the manifest names the same digest, and a record without one counts as differing (D7).
- **Applies to:** cards 9, 10, 12

### Decision: the release frames are frozen and need no protocol bump

- **Decision:** the offer, fetch and chunk frames are frozen like the update frames, and `ProtocolVersion` stays as it is, since both ends' control dispatch drop an unknown frame.
- **Applies to:** cards 7, 9

### Decision: tier0 budget

- The cards' new and widened tier0 tests add about seven and a half seconds to one tier0 run: cards 2 (1 s), 3 (0.5 s), 4 (1 s), 5 (0.5 s), 6 (1 s), 8 (1.5 s), 9 (1.5 s), 12 (0.5 s); cards 7, 10 and 11 add none measurable.
