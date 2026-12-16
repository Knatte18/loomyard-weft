---
round: 1
entries:
  - key: kept-build-git-leads-server-to-operator-files
    status: closed
    finding: F1
    reason: "b80fa63a6: copyDir in buildstore.go skips the top-level .git, which covers both keepBuiltTree and layOut, so InitEmpty in layOutTree runs on a tree with no run-made .git"
  - key: live-run-redirects-server-work-in-reused-dirs
    status: closed
    finding: F2
    reason: "b80fa63a6: runDir.empty removes and remakes the directory under a separate identity, and copyTree, copyDir and copyFile read through an os.Root after an Lstat refusal of a non-directory source"
  - key: own-user-reexec-misses-inherited-child-reap
    status: closed
    finding: F3
    reason: "746c5d52c: EnterOwnUser calls reapReplacedImageChildren() first, before any child starts, and its doc comment says so"
---
