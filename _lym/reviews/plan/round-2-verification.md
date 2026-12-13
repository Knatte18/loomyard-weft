---
round: 2
entries:
  - key: real-git-shim-root-follows-caller-environment
    status: closed
    finding: F14
    reason: "No fix commit, checked in the uncommitted _lym plan: card 1 adds GitShimScriptHeader and IsGitShimDir (root or header), card 2 RealGit skips by it and has the moved and unset state-home rows, card 9 opens the script with the header and lists it under Uses."
  - key: shim-repo-lookup-fails-without-work-tree
    status: closed
    finding: F15
    reason: "No fix commit, checked in the uncommitted _lym plan: card 8 Repo turns a GitError into an empty Toplevel with CommonDir from the first stdout line or empty, card 7 passes an empty CommonDir and refuses a forwarded call with empty Toplevel, and both proposed test rows are in."
---
