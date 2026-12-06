---
round: 2
entries:
  - key: area-root-env-constant-duplicates-tmux-tempdir-env
    status: closed
    finding: F12
    reason: "Commit 8cb557019 removed areaRootEnv; sessionPlaces in internal/areacli/session.go now reads and names tmuxTempDirEnv (geometry.go) at all uses, with the refusal wording kept, and no areaRootEnv remains in the package."
---
