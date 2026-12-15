---
round: 1
entries:
  - key: orchcli-test-handwrites-orch-config
    status: closed
    finding: F1
    reason: "Commit 16d5046ba replaces the os.WriteFile of orch.yaml in internal/orchcli/watch_test.go with configengine.Set(fabricengine.ConfigDirs(c.location), orchengine.ConfigSpec(), configengine.LayerWorktree, ...), fails on its error, keeps the 160000 assertion, and go vet ./internal/orchcli passes."
---
