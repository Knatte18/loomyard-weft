---
round: 1
entries:
  - key: risk-profile-meaning-change-no-reinterpretation
    status: closed
    finding: F1
    reason: "Commit 38310f56e adds RiskProfileSettingsReinterpretationID and FlagRiskProfileSettings in gateslot/reinterpret.go, registered after the OwnScope entry in configreg.go with a test in reinterpret_test.go."
  - key: codekeypath-hand-built-key-name
    status: closed
    finding: F2
    reason: "Commit 1377fd791 makes codeKeyPath in loomengine/codeprofile.go return FullKeyName(segmentKey(areaCode, leaf))."
  - key: template-comment-bare-leaf-key-names
    status: closed
    finding: F3
    reason: "Commit 8efab6812 makes the risk comment in gateslot/template.yaml name loom.code.max_bounces, loom.code.hard_max_bounces, loom.code.reviewer_model and loom.code.reviewer_fan in full."
---
