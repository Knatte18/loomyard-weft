```yaml
lens: repo-invariants
outcome: reported
```

Task: the repo-invariants lens over cards 1-12: test seams and tier tags, doc text a card falsifies, and card order.

**List: per card, each invariant checked**

No card creates a test file, so the tier-tag invariant holds for all twelve. The one reflective seam test in `lymnet` is `TestDecodePairing`.

| Card | Seams | Doc text | Card order |
| --- | --- | --- | --- |
| 1 | Held: `Node` and `nodeJSON` carry no seam marker | Held | Held |
| 2 | Held: lists `PeerHello` and the rows for the three new types | Broken: `PATTERN-peer-join.md` (finding 2) | Held |
| 3 | Held: `Hello` and `Handoff` change comments only, `TestDecodePairing` is listed | Broken: `PATTERN-peer-join.md` (finding 2) | Held |
| 4 | Held: golden settings and stand-in listed | Held: `lym peer approve` still approves, so the entry stays true | Held |
| 5 | Held | Broken: `PATTERN-gate-farm.md` (finding 1), `PATTERN-peer-join.md` (finding 2) and `removedVerbs` (finding 5) | Bar and admission values follow from one card to the next: held |
| 6 | Held | `doc.go` files listed. Broken: `removedVerbs` (finding 5) | `AdmitPeerBlocked = 5` fits what card 5 leaves: held |
| 7 | Held: `PeerOffer`, `PeerLink`, `TestDecodePairing` and `allowedNetworkEncoders` listed | Broken: `PATTERN.md:55` (finding 3), `internal/gateslot/doc.go` (finding 6), `removedVerbs` (finding 5) | One point open (note below) |
| 8 | Held: `writeSetupRecordFile` listed | Held: `PATTERN-peer-join.md` and `PATTERN-cli-cobra.md` listed | Held |
| 9 | Held: `unboundedWaitFiles` listed | Broken: `PATTERN-lym-files.md` (finding 4) | Held |
| 10 | Held: `meetOnTestAddresses` and `startPair` listed | Broken: `PATTERN-lym-files.md` (finding 4) | Held |
| 11 | Held: both implementers and the `cmd/lym` parity test listed | Held: `PATTERN.md` and the background listed | Held |
| 12 | Held | Held | Held |

**Findings**

1. **MEDIUM, consistency, `05-role-decides-runs.md` (Edit list).** Card 5 drops the farm's origin check, which falsifies the background of `PATTERN-gate-farm`, and no card corrects it.
   - The background says "Both machines approve the hub: the sender's `gate.farm.peers` and record, and the server's policy at every lease." After card 5 the farm admits any hub of a covered sender.
   - Card 5 does not list the file. Card 7 lists it but "changes no rule but the test and wording it names", so nothing states that this bullet changes.
   - The decision record keeps only the entry's text, not the background's bullets.
   - Fix: card 5 lists `pattern/PATTERN-gate-farm.md` and rewords lines 49-51 to the covered sender, leaving the entry and the Rule line alone.
   - Evidence: `pattern/PATTERN-gate-farm.md:49-52`; card 5 lines 121-122; card 7 line 368.

2. **LOW, consistency, `02-encrypted-peer-link.md`, `03-one-slot-pool.md`, `05-role-decides-runs.md` (Edit lists).** Three cards falsify `pattern/PATTERN-peer-join.md`, and it is first edited in card 7.
   - Card 2: line 27 says a link goes "to whoever claims an approved peer's name and public key". From card 2 the key must be proven.
   - Card 3: line 42 describes "an approved peer's slot cap", which no longer exists.
   - Card 5: line 39 says "a hub not named gets no grant".
   - Fix: each card lists the file and changes its own line. Card 7 replaces the sections later.
   - Evidence: `pattern/PATTERN-peer-join.md:27,39,42`.

3. **LOW, consistency, `07-peers-learned.md` (Edit list).** Card 7 deletes `lym peer approve` and the pairing code, but the `PATTERN.md` entry that names them changes only in card 9.
   - During cards 8 and 9 the constraint index names a deleted verb as the only way to approve.
   - Card 7's text search covers `pattern`, not `PATTERN.md`, so it does not show the hit.
   - Fix: card 7 edits the entry to the declared text, or states that card 9 does.
   - Evidence: `PATTERN.md:55`; card 7 line 360; card 9 lines 130-134.

4. **LOW, consistency, `09-join-over-ssh.md` and `10-wsl-status-feed.md` (Edit lists).** Both add files to lym's state on disk, and neither lists `pattern/PATTERN-lym-files.md`, which describes what the peer directory holds.
   - Card 9 adds the `HostKeyPath` files and the link socket. Card 10 adds the feed file at `TailnetFeedPath`.
   - Line 138 places the Windows script "On a farm machine in WSL". From card 10 a send-only WSL machine gets one too.
   - Fix: both cards list the file and add their members, and card 10 corrects line 138.
   - Evidence: `pattern/PATTERN-lym-files.md:130,138`.

5. **LOW, consistency, `05-role-decides-runs.md`, `06-leave-block-and-forget.md`, `07-peers-learned.md`.** The cards remove `lym peer serve`, `revoke`, `offer` and `approve`, and none extends `removedVerbs`.
   - That table "lists the commands lym no longer has", and `TestRemovedVerbs_NamedNowhere` uses it to refuse sources that still name one.
   - The plan relies on one-time greps instead, so a stale way forward left behind passes every gate.
   - Fix: each card adds the verbs it removes to the existing `removedVerbs` table. No new test is needed.
   - Evidence: `cmd/lym/removedverbs_test.go:17-28,43`.

6. **LOW, consistency, `07-peers-learned.md` (Texts).** The search leaves out `internal/gateslot`, whose package doc speaks of approvals.
   - The doc says "A peer approval with no cap of its own offers that count, the one the farm ran on before approvals sized its pool."
   - Card 3 lists this file for the pool wording, but approvals still exist then, so card 3 has no reason to remove the word.
   - Fix: card 7 adds `internal/gateslot` to the search and `internal/gateslot/doc.go` to its Edit list.
   - Evidence: `internal/gateslot/doc.go:172`; card 7 line 360.

**Not settled: card 7's order.** Card 7 deletes `Approve` and `MakeOffer` but lists nothing in `internal/machinecli`. My inherited notes place calls from the group `SetServing`/`RecordPeerServiceStarted`/`Approve`/`Revoke`/`MakeOffer` at `internal/machinecli/start_test.go:777,798,874`, without saying which call is on which line. If `serveOwnUser` still approves a peer after card 5, that test package does not compile at card 7. The same question applies to `lymnet/farmserve/serve_test.go:200` and `connection_test.go:68`. I had no tool calls left to check, so this is not filed as a finding.

**Tool calls (6)**

1. Grep for `lym:seam` markers and reflective tests: the manifest names no seam inventory.
2. Grep of `PATTERN.md`, `pattern/` and every `doc.go` for peer wording: most of these files were not in the manifest.
3. List of the `cmd/lym` scans and their allow lists: not opened before.
4. `networkowner_test.go`, `removedverbs_test.go` and `daemonwakeups_test.go`: the rules new files and removed verbs must meet.
5. `spawnobservability_test.go`, `tierpurity_test.go` and `networkmodule_test.go`: the spawn, tier and layering rules.
6. Grep of further pattern backgrounds plus the `farmcore` and `peerservice` docs. The output was cut to a preview, so only its first lines, on `PATTERN-cli-cobra.md`, were used. The other backgrounds in that call are unchecked.

I created no throwaway repository.
