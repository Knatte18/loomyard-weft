---
round: 1
entries:
  - key: repeated-literals-with-named-constant
    status: closed
    finding: F2
    reason: "638a13ce2: branchCheckoutsInProcess uses localHeadsPrefix for both refs/heads forms, reflogFile uses plumbing.HEAD and the new reflogDirName, and isPlainPathspec uses refGlobCharacters."
---
