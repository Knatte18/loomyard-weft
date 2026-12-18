---
round: 4
entries:
  - key: card9-edits-nonexistent-farmserve-test-ref
    status: closed
    finding: F25
    reason: "Card 9's Edit list now names lymnet/farmserve_test#TestThePeerServiceWritesThePolicyOnceItsDirectoryExists (09-peer-service-discovers.md line 15)."
  - key: card9-inwsl-misses-kernel-release
    status: closed
    finding: F26
    reason: "Card 9's Intent now has InWSL report WSL by WSL_DISTRO_NAME, the WSLInterop file, or /proc/sys/kernel/osrelease naming microsoft, with peerservice declaring the path and mark itself (lines 39-40)."
  - key: card12-lacking-root-steps-not-via-helper
    status: closed
    finding: F27
    reason: "Card 12 lists internal/peercli#lackingRootSteps in Uses and its Intent reads the lacking root steps through lackingRootSteps with farmUserPending false and the distribution name d.wsl returns (lines 32, 47)."
  - key: card6-omits-farminstallcommand
    status: closed
    finding: F28
    reason: "Card 6 lists internal/gatecli#farmInstallCommand in Edit and its Intent says the reworded way forward replaces what that function returns, which runFarmPair's lacking line and farmLackingWarning both call (lines 8, 31)."
  - key: lacking-lines-promise-installs-offer-never-carries
    status: open
    reason: "This entry maps to F29, which is not among the findings the fixer reported fixed for this check, so it stays open."
  - key: card12-hardcodes-ly-orch-address
    status: closed
    finding: F30
    reason: "Card 12 now prints lym creel post <machine>::<shortname>:orch composed with agentname.FormatMachineAddress(peer, \"<shortname>:\"+agentname.RoleOrch) with no literal shortname, and both agentname symbols are in Uses (lines 33-34, 55-57)."
---
