---
round: 1
entries:
  - key: codex-manifest-marks-undelivered-claude-md-native
    status: closed
    finding: F1
    reason: "6354ff2d2: claudeFileCandidates in codexengine/manifest.go emits the workDir CLAUDE.md as DeliveryOmitted with a Reason when heddleRendered(AGENTS.override.md) holds and the file is not in launched.unread, and TestPrepare_WritesTheManifest expects DeliveryOmitted."
---
