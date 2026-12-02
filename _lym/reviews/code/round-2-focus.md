---
round: 2
focus:
  - "internal/gateslot/reinterpret.go and internal/configreg/configreg.go: the diff makes a hub's gate.risk.high_profile and gate.risk.low_profile lay every loom.code key of the named profile, where before only loom.code.max_bounces and loom.code.hard_max_bounces were taken. Settle whether a configreg.Reinterpretation covers that meaning change, and whether it flags a hub value with a way forward."
  - "internal/loomengine/codeprofile.go, ApplyCodeProfile, checkLaidCodeModels and checkLaidCodeFans: settle whether each value the loom config load (LoadConfig in internal/loomengine/config.go) refuses is also refused when laid from a profile block, for the model lists, review_parent_timeout_min and the fan keys, and whether a loom.code value that is no mapping is refused."
  - "Every message and comment the diff adds or edits that names a loom.code key, including internal/loomengine/codeprofile.go and internal/gateslot/template.yaml: settle whether each name is rendered in full through the key-name helpers or written as the full dotted name."
  - "internal/loomengine/config_test.go, TestApplyCodeProfile: settle whether each refusal ApplyCodeProfile adds is pinned by a row that would fail were that refusal removed."
  - "internal/runprofile/doc.go, internal/loomcli/doc.go and _lym/landing/summary.md: settle whether the docs the diff touches still describe a budget-only risk profile, and whether the change description's door call fits a diff that changes what a config setting means."
---
