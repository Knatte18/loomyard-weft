---
round: 1
entries:
  - key: no-cd-rule-text-copied-into-second-store
    status: closed
    finding: F1
    reason: "10243b5c9 deletes subagentbrief.go and adds heddleengine.ShellDirectoryRule, reading lym-shell-directory from the embedded shipped store; both engines' subagentPassage compose the brief from it, and the noCDBrief test const matches"
---
