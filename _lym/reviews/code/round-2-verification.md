---
round: 2
entries:
  - key: attach-host-form-names-declared-twice
    status: closed
    finding: F1
    reason: "commit 74687f42c sets the reed root Use to areacli.HostAttachCommand (internal/reedcli/cli.go:150) and the pre-run skip to cmd.Name() == areacli.HostAttachCommand (cli.go:174), so the word is declared once in hostexits.go:28."
---
