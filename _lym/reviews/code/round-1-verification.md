---
round: 1
entries:
  - key: claude-code-markers-break-plugin-tree-hash
    status: closed
    finding: F1
    reason: "267dbe87b and 0d4df5aa4: treeHashesTo (holds.go), used by both Holds and mirrorPlugin, hashes diskTreeWithout(dir, inUseDir, orphanedMarker), which never reads the top-level .in_use/ or .orphaned_at; constants in installed.go, TestHolds row MarkersOfClaudeCode and the doc.go sentence are present, and DiskTree over the extracted tar is unchanged"
---
