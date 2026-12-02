---
round: 1
entries:
  - key: capped-run-agent-call-bypasses-tmux-refusal
    status: closed
    finding: F1
    reason: "643d7f11a makes cappedCall in internal/gatecli/detachfront.go return uncapped for runAgent && runsTmuxTier && !namesPackage, so runTest's tmuxTierRefusal refuses it in-process; the comment names the case and b88337110 pins both rows in cli_test.go"
---
