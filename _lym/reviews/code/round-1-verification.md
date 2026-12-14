---
round: 1
entries:
  - key: git-tag-shell-split-word-passes-audit
    status: closed
    finding: F1
    reason: "cae52afba and 8cc4e904b: gitTagListsOnly takes invocation.splitting, so a split word, option values included, keeps git tag mutating outside list mode, at the -- branch too and when ahead of the list option; rows and doc comment added, with $(pwd) for the proposed $(cat f)"
---
