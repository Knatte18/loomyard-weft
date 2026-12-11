---
round: 1
entries:
  - key: strand-guid-path-traversal-launch-script
    status: closed
    finding: F1
    reason: "4385e597b adds isPlainFileName (panebin.go), so stageLaunchScript warns and returns composedLine and removeLaunchScripts warns and skips a traversing GUID, with the ../escape test row; 8376d377d pins the removal side"
---
