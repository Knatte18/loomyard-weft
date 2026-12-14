---
round: 2
entries:
  - key: dev-mode-unbounded
    status: closed
    finding: F1
    reason: "No fix commit, uncommitted diff of decision-record.md: D15 Bound bars a dev-mode and a non-dev server from sharing a port, D1 names the exception, and a D15 tier1 bullet checks the new port and the refused POST."
  - key: dev-mode-hub-path-outlives-dev-mode
    status: closed
    finding: F2
    reason: "No fix commit, uncommitted diff of decision-record.md: D15 marks a /hubs path taken in dev mode and a serve without --dev drops it, D1's kept-paths sentence matches, and the D15 tier0 bullet covers the drop."
  - key: hub-container-not-resolvable-as-worktree
    status: closed
    finding: F3
    reason: "No fix commit, uncommitted diff of decision-record.md: D3 resolves recorded and handed hub paths as primeOfHub does (internal/machinecli/forget.go:213-233), moved into internal/hubgeom, and drops a handed path no prime resolves from."
  - key: account-windows-no-seam-reader
    status: closed
    finding: F4
    reason: "No fix commit, uncommitted diff of decision-record.md: D3 reads windows via hubgeom.ReadAccountOverview (internal/hubgeom/beammodes.go:362), which uses shuttleengines.AccountKeeper, never claudeengine, and D10 H4 draws from it or nothing."
---
