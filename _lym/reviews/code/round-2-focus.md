---
round: 2
focus:
  - "internal/claudecli/machine.go operatorLaunchInTenter and startOperatorSession, with internal/tenting/tenting.go Confinement.Argv: under the tenting switch, does the account's CLAUDE_CONFIG_DIR (and every other launch.Env entry, including empty values meant to unset a name) reach the Claude process inside tenter, given tenter's README says the program's environment holds only the names its policy keeps? If an env prefix is used inside the confinement, is the `env` binary reachable on the PATH the policy grants, and does TestConfinement_Argv pin the exact argument list?"
  - "internal/shuttleengine/config.go ConfigSpec, internal/gatecli/gateload.go configDirs and fabricengine.ConfigDirs: can a task worktree's local config layer set shuttle.tenting false and so run that task's gate tiers and relaunches unconfined, and does the diff's code, docs and change description match whichever choice the decision record now states?"
  - "internal/gatecli/tenting.go gateConfinement, internal/gatecli/doc.go Confinement section, the shuttle template.yaml tenting comment and docs/overview.md gate paragraph: the record says a gate test run has no network. Is that rule either checked against _tenter-gate/grants.yaml or stated as the operator's duty in those docs?"
---

The first entry follows the round-1 BLOCKING defect.
The other two follow the open decisions the parent was asked to settle.
