---
round: 1
entries:
  - key: wiring-go-past-file-length-ratchet
    status: closed
    finding: F1
    reason: "Commit 70023d8ca dropped the RunScratchDir comment; internal/loomcli/wiring.go is 1663 lines, equal to the ratchet entry at cmd/lym/filelength_test.go:46, and the GuardCommand line stays at wiring.go:953."
  - key: markers-narrow-clitree-and-overview-tests
    status: closed
    finding: F2
    reason: "Commit 3146ceb0b makes the marker at cmd/lym/clitree_test.go:321 and internal/pattern/overview_test.go:15 read card batch webster webster-fix darn-write code-burler-fix harden-burler-fix harden-live pr-review adopt darn-guards parent-align finalize, as the finding asks."
  - key: pattern-test-speed-background-not-updated
    status: closed
    finding: F3
    reason: "Commit a0b1f365c adds the darn-guards row to the Gate keys table (line 64), rewrites the whole-repository guard bullet to name darn-guards parent-align finalize (line 173), and adds the CLI form and overview bullet (line 180)."
---
