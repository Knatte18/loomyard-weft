---
round: 2
focus:
  - "`shuttleengine.ConfigSpec` (internal/shuttleengine/config.go) classifies `tenting` as `CategoryConfinement`, which changes the set `configengine.LocalDenied` derives. Does every test and document that pins or lists shuttle's denied keys agree with it, including `wantLocalDenied` in internal/configreg/configreg_test.go?"
  - "`gateConfinement` (internal/gatecli/tenting.go) and `operatorLaunchInTenter` (internal/claudecli/machine.go): what does each do when the shuttle config load fails because a hub worktree's `_lym/config/shuttle.yaml` is refused? Does that behaviour agree with what the preamble of docs/research/llm-code-run-unconfined.md and its entry in docs/research/README.md claim about proposed change 11?"
  - "`ValidateWorktree` and YAML merge keys: a worktree layer holding `<<: {tmux: evil}` gives the leaf path `<<.tmux`, which no classified entry covers. Does the template fill write every missing template key as an explicit node before the decode, so that the merged value cannot take effect? Settle it for the load path the diff changes."
---
