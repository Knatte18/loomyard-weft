```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the change set.

**Findings:** no findings at BLOCKING or MEDIUM. One LOW:

- **LOW**, `internal/configengine/doc.go:19-24` (stale sibling). The package doc says an emptied layer cannot come through the editor. It doesn't say that `Unset` of a layer's last key now leaves a comment line, `SparseBaseHeader` or `emptyLayerComment`, never zero bytes. The `Unset` doc comment in `set.go` carries the new rule, so the two are consistent but not complete. Optional one-line addition. Evidence: doc.go lists `[Unset]` only as "removes dotted keys … the same way".

**Twin checks that agree:**
- `internal/configsync/configsync.go:427-428` already swaps `SparseBaseHeader` in for an emptied sparse base, the same rule `Unset` now follows. `yamlengine.RemoveKeys` has no other non-test caller (`configsync.go:451` is one more, covered by the same caller-side check at lines 427-428).
- The `emptyGateConfigFile` helper's trim-to-empty test matches the emptiness test in `edit.go:269`: both treat whitespace-only as empty and a comment-only file as non-empty. So the listener keeps its last config for a blank file but reads a comment-only file, which is what `Unset` now writes.
- `runFarmListen` and `rereadListenerConfig` both use the one helper. No second copy of the loop is left in `farm.go`.
- In `edit_test.go`, `restores: true` is on the three rows that exercise the restore writes at `edit.go:213` and `edit.go:273`. The other abort rows either have no pre-existing file to restore or restore nothing.

**Tool calls (3 of 6):**
1. `grep` for `RemoveKeys(` callers, empty-file checks via `TrimSpace`, and doc mentions. My context lacked the repo-wide twin list.
2. `sed` on `configsync.go` 425-470 and `doc.go` 15-30. My context lacked both files' text.
