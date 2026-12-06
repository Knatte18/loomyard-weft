---
round: 1
entries:
  - key: research-preamble-not-updated
    status: closed
    finding: F1
    reason: "Commit 373aa307a changes the report preamble's outcome and the docs/research/README.md Outcome line to open with `open;` and name what was done to internal/beamcli, leaving status: open."
  - key: no-shared-rig-tier1
    status: closed
    finding: F2
    reason: "Commits 97efdb64d and 7de23073d fold five landing tests into TestHubDobbyDeps_LandingSeamsOverOneRig and both orch-mail tests into TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy, each as subtests over one rig; RunSettingsReadTheBoardOncePerTick keeps its own rig, as the finding allowed, and the summary states why."
---
