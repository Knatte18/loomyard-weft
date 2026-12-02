---
round: 1
entries:
  - key: parity-fixture-gate-template-string-edit
    status: closed
    finding: F1
    reason: "Commit 78fe0c416 deletes gateLayerRefusing, writes gateslot.ConfigTemplate() unchanged, and sets refuse_raw through configengine.Set over gateslot.ConfigSpec() at LayerDefault, which LayerFile resolves to the board's gate.yaml."
  - key: verb-test-hand-written-engine-config
    status: closed
    finding: F2
    reason: "Commit 20c27412e drops the three hand-written codex.yaml and claude.yaml literals and writes them through configengine.Set over codexengine.ConfigSpec() and claudeengine.ConfigSpec() at LayerWorktree and LayerLocal, which LayerFile resolves to ConfigFile and LocalFile of the anchor."
---
