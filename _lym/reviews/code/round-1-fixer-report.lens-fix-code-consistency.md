```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check (`fix-code-consistency`) of the fix change set against its siblings, callers and docs.

Findings whose set I left unchecked: none.

no findings

Checked:
- **F1:** none of the key and mark call sites takes the pending lock while holding a key lock, and none takes the record lock under the pending lock.
- **F2:** `LearnPeer`, `AdmitPeer` and `Join` all use `keepPeerKey`. The other `ensurePeerKey` site, in `lymnet/peerengine/offer.go`, never dropped a mark, so it is outside the finding.
- **F3:** `DiscoveryKey` and `markProved` both handle the new return of `dropMarkedPastCap`.
- **F4, F6, F7:** the search for statements about blocks, marks and bounds showed no stale twin.

Throwaway repositories created: none.

Tool calls:
- `grep` for the key and mark call sites: my context held only the files the fixer read, not every caller across `lymnet`, `internal`, `cmd` and `tools`.
- `grep` for statements about marks, blocks and bounds in Go and Markdown files: my context did not cover the rest of the docs, patterns and contracts.
