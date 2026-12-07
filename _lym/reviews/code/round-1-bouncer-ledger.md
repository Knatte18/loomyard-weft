---
round: 1
ledger:
  - key: grants-config-key-short-name
    rounds: [1]
    status: open
    class: consistency
    severity: BLOCKING
    fix: mechanical
  - key: selvage-pane-starts-bare-shell
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: write-grant-symlink-bypasses-host-input-check
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: overview-area-paragraph-stale
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: sparse-switch-write-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: device-exemption-covers-every-device
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: empty-area-path-falls-back-to-host
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: areapath-doc-overstates-cut
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: lym-reed-tmux-conf-dropped-undocumented
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: zsh-fish-get-no-area-prompt-history
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: design-wrong
  - key: machine-id-assertion-may-pass-vacuously
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: areaengine-doc-dev-tty-read-only
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised findings in three areas: how an area pane's shell starts (Selvage split, zsh and fish),
what the grant list lets through (symlinked write grants, device exemption, empty PATH cut),
and the docs and tests around both.
Every key is first raised here.
