---
round: 1
entries:
  - key: operator-launch-tenter-drops-claude-config-dir
    status: closed
    finding: F1
    reason: "95b4c0acb makes tenting.Confinement.Argv take env and emit run -- env, -u NAME for empty values then NAME=VALUE in sorted order before program and args (zero Confinement unchanged); operatorLaunchInTenter passes launch.Env and keeps it set; TestConfinement_Argv gains the literal row [run -- env -u X CLAUDE_CONFIG_DIR=/a /usr/bin/claude --continue]; 577b22ac2 resolves the binary on the host PATH and names the env policy requirement in internal/claudecli/doc.go"
---
