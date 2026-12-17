---
round: 1
entries:
  - key: answerer-guard-refuses-output-paths
    status: closed
    finding: F1
    reason: "626fca5fe puts output-paths in the loom entry of lymReadOnlyAllowed (internal/shellguard/readonly.go), extends the map comment and adds the loom_output_paths allow row in rows_integration_test.go."
  - key: output-paths-refusals-lack-way-forward
    status: closed
    finding: F2
    reason: "a18b3ae08 and cf206762d end both the config-load and record-read refusals in internal/loomcli/outputpaths.go with a way forward clause; neither names a command the read-only guard refuses."
---
