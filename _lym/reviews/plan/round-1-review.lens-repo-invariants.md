```yaml
lens: repo-invariants
outcome: reported
```

**Lens: repo-invariants.** I checked each card for test seams, tier tags, doc text it makes false, and whether it can pass its own gate given the cards before it. Two cards break an invariant that no card lists.

**Per card, each invariant checked:**
- **Card 1 (peerengine):**
  - Tier tag: held. Its tests are stated as tier0.
  - Hermetic-env test: held. The package spawns no git.
  - `doc.go`: held.
  - Card order: held. It has no dependency.
- **Card 2 (gate.farm.peers):**
  - Template-key classification seam: held. The card edits `ConfigSpec`, the template and `TestLoadConfig`.
  - Docs: held. `doc.go` is extended.
- **Card 3 (peercli):**
  - The `newRoot` walk and registration oracle cover it: held.
  - `PATTERN-cli-cobra` Package naming: held. The card extends it.
  - Card order: held. It lists cards 1 and 2 under After.
- **Card 4 (shell guard):**
  - The `checkTexts` init check and the `norecoverydeny_test.go` scan: held. Go literals are scanned only in the webster, shed and loom packages, so the refusal texts of cards 3, 7 and 9 are outside the scan.
- **Card 5 (farmwire):**
  - Message field-name seam test: **broken**, see F1.
  - Protocol literal in tests: held. A search found no literal 14.
  - `doc.go`: held.
- **Card 6 (farmcore):**
  - `BarNoPeer` shifting the iota values: held. Tests use the names, and `farmBar` cannot meet `BarNoPeer` before card 9.
  - Docs: held.
- **Card 7 (farmserve policy):**
  - Card order against card 9 and its tier1 gate: **broken**, see F2.
  - `pairings.go` file header: **broken**, see F3.
  - `farmserve/doc.go`: held.
- **Card 8 (farmlisten):**
  - `DownReason` and `doc.go`: held.
  - A reflective seam over `State`: not checked, because my tool budget ran out.
- **Card 9 (sender routing):**
  - Tier1 farm tests stay admitted: **broken**, see F2. The card's claim that "every tier1 farm test is admitted as today" is false.
  - One-farm text: held. `docs/gate-farm.md` and `farmmachine.go` are listed. The comment at `internal/hubview/gateruns.go:200` ("A listener connects to one farm machine at a time") stays true.
- **Card 10 (acceptance test):**
  - Inherits F2. Its `farmkit.PolicyFile` accepts `farmkit.Peer` for `farmkit.Origin`, which the rig's pairing never names.

**Findings:**

**F1. BLOCKING, consistency. Card 5, `05-farmwire-peer-fields.md`.**
- Card 5 adds `Peer` and `Origin` to `Pairing` and `Refusal` to `QueueReport`.
- A test in the same file pins each message's JSON field names:
  - `Pairing`: `{"hub", "token", "sha256", "handshake_version", "install_dir", "candidates"}`.
  - `QueueReport`: `{"slots", "holders", "queued", "hold,omitempty"}`, under the `//lym:seam internal/farmwire#QueueReport` marker.
- The card lists only `TestDecodePairing`, so the field-name test fails at card 5's own gate.
- Evidence: `internal/farmwire/pairing_test.go:53`, `:185`, `:229`.
- Fix: card 5 also edits that field-names test, adding `peer,omitempty` and `origin,omitempty` to the `Pairing` row and `refusal,omitempty` to the `QueueReport` row.

**F2. BLOCKING, design. Cards 7, 9 and 10.**
- `ProbeFlags`' policy approves `farmkit.Peer` (`"peer"`) for `farmkit.Origin` (`https://example.invalid/hub.git`).
- After card 9, gatecli's real pairing names a different peer and origin:
  - The peer is `machinename.Name()`, the real host name. The rig reads it at `farmrun_integration_linux_test.go:180`, and `machinename` has no env override.
  - The origin is `fabricengine.HubOriginURL`. For a hubforge hub that is a local warp path (`internal/hubforge/hub.go:145`).
- So every gatecli tier1 farm test is answered `AdmitPeerUnapproved`. Those tests reach `ProbeFlags` at `farm_integration_linux_test.go:283`, `farmrun_integration_linux_test.go:319` and `pair_integration_linux_test.go:133`.
- The sender record that card 9 writes through `writeSenderRecord` covers only the sender side.
- Between cards 7 and 9 it is worse: card 7's `checkServable` refuses a pairing with an empty peer or origin, and gatecli sends no peer or origin until card 9. The tier1 batch gate therefore fails unless cards 7 and 9 share a batch, and the overview states no batching.
- Fix:
  - Have farmkit's policy, or a rig-built `-test-policy`, approve the rig's `machinename.Name()` for the rig hub's origin URL.
  - Card 10 builds its policies from the same two values.
  - Either fold card 7's `checkServable` refusal into card 9, or state that cards 7 to 9 run in one batch.

**F3. LOW, consistency. Card 7, `internal/farmserve/pairings.go`.**
- The file header at `internal/farmserve/pairings.go:1` says the stored pairings are "one file per hub".
- Card 7 moves them to a directory per peer (`<peer>/<hub>.json`), which makes the header false.
- Card 7 targets the members it changes but not this header.
- Fix: card 7 also rewrites the header, for example "keeps the server's stored pairings, one file per peer and hub".

**Tool calls:**
1. grep of `machinename` env reads, `newFarmRig`, Bar iteration in tests and protocol literals: needed to know whether a test's machine name or origin can match `farmkit.Peer` and `farmkit.Origin`.
2. `farmRig` body and the hubforge origin: needed for the rig's pairing peer and origin.
3. hubforge package path and origin, `ProbeFlags` callers in gatecli, testmain enforcement files: needed to find the callers card 7 relies on.
4. Hermetic-env test, reflective tests, one-farm wording across docs and `pattern/`: needed for the seam and doc-text checks.
5. The `hubview/gateruns.go` one-farm comment and `pairing_test.go`'s use of reflect: needed to judge those two sites.
6. `pairing_test.go` test names and field lists: needed to confirm the field-name seam test.

I created no throwaway repository.
