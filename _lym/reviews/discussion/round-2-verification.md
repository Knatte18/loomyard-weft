---
round: 2
entries:
  - key: plugin-tree-install-condition-never-settles
    status: closed
    finding: F1
    reason: "No fix commit, edit uncommitted in _lym: decision-record.md D1 lists git file modes (100644, 100755, 120000), maps cache files to them so no umask enters, and the tier 0 row checks a tree mirrored under another umask"
  - key: pin-outside-tent-guards
    status: closed
    finding: F2
    reason: "No fix commit, edit uncommitted in _lym: D3 puts the pin under standalonestate.UserStateDir, which tentGuards guards (tenterreach.go:82), its Bound names that guard, and D6 puts the refused-serial record beside the pin"
  - key: interrupted-plugin-mirror-loses-plugin
    status: closed
    finding: F3
    reason: "No fix commit, edit uncommitted in _lym: D1 and D6 decide installed from the installed-plugins record named through a lymrelease constant, a named plugin with a missing cache directory does not match, and the tier 0 row covers it"
---
