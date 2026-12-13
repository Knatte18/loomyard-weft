---
round: 1
entries:
  - key: symlinked-autorun-directory-escapes-list
    status: closed
    finding: F1
    reason: "30e72167c: isAutorun in autorunfiles.go also matches a path ending at a file pattern's directory, case-folded at any depth, so .vscode and web/.vscode count; TestTouched has both rows and launch.json stays in Lookalikes"
  - key: under-lock-merge-head-lands-unchecked
    status: closed
    finding: F2
    reason: "30e72167c: landUnderLock runs autorunStop inside the retry loop right after mergeAndGate, before every landing step and the joined batch branch, and keeps a halted run out of batches; TestFinalize_AutorunFiles has the under-lock row"
  - key: approval-binds-head-not-reviewed-working-copy
    status: closed
    finding: F3
    reason: "d6ee44503: autorunApproveVerb refuses with a way forward when verifytree.DirtyPaths reports uncommitted paths, before reading the head or the touched files, wired in autorunApproveCmd, with the RefusedWithUncommittedPaths row"
---
