---
round: 1
entries:
  - key: stored-pairing-missing-from-sole-parsers
    status: closed
    finding: F1
    reason: "9aca80d70 adds the bullet for the farm server's stored pairing (internal/farmwire, DecodePairing) under Formats and their sole parsers in pattern/PATTERN-sole-parsers.md; no PATTERN.md rule line changed by it"
  - key: wsl-command-line-declared-twice
    status: closed
    finding: F2
    reason: "fa3df60d9 declares farmwire.WSLAsRoot, uses it in farmserve's runningError and renderPairCommand and removes gatecli's wslAsRoot, keeping wslProgram; only test files still spell the line"
  - key: pair-test-spells-lymdirs-names
    status: closed
    finding: F3
    reason: "fa3df60d9 builds the three paths in pair_integration_linux_test.go from lymdirs.FarmStartScriptPrefix+pairing.Hub, FarmServerPidName and FarmServerBinDirName"
---
