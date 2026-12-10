---
round: 1
entries:
  - key: harden-sandbox-writes-prime-worktree-layer
    status: closed
    finding: F1
    reason: "86a10b479 makes commitSandboxConfig (internal/hardencli/cli.go) take the board dir from fabricengine.ConfigDirs(prime).Board and write friction.model through configengine.Set at LayerDefault inside fabricengine.NewBolt(boardDir).PullThenCommitWritten with NewMutations(filepath.Dir(boardDir)), returning loom's ConfigFileRel; the LayerWorktree Set and CommitAnchoredPaths on the prime are gone, a skipped pull is an error, and TestSandboxVerbs checks the committed Bolt loom.yaml"
  - key: bolt-beam-per-task-values-unchecked
    status: closed
    finding: F2
    reason: "508199bfd removes the LayerDefault skip from LoadConfig's TaskSettingKeys loop (internal/dobbyengine/config.go) so Bolt beam.yaml values are checked, 9d56042fa adds the hub file's `lym config beam --layer default` way forward to that refusal, and TestDispatchLayers gains the prime no-layer autonomy=maybe row refused with code 1 and the board beam.yaml keeping its seed"
---
