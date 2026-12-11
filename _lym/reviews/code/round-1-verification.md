---
round: 1
entries:
  - key: records-placeholder-uses-code-anchor-not-weft
    status: closed
    finding: F1
    reason: "10a79ef5c adds Config.RecordsDir set from dirs.Records (config.go:241, filled by fabricengine.ConfigDirs from RecordsWorktree) and passes it at every site instead of the anchor (tenter.go:121/215/366 via codeRunConfinement/revivalLine/checkTenterStart, machine.go:346), forAgent refuses a declared records placeholder with an empty root, the comments are rewritten, and the hub fixture now pins records and records_git_dir from its own records checkout; 3ad8ba401 and 3cc956807 only refactor to pass cfg and add tests."
---
