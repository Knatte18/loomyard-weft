---
round: 2
focus:
  - "internal/areacli/area_test.go, subtest APaneWritesOnlyTheGrantedDirectories of TestArea, against the rule on the hub's creel directory in internal/areaengine/ruleset.go and the rights TestRuleset pins in internal/areaengine/ruleset_test.go: does each probe's expected answer agree with what tenter v0.1.0 grants for that rule?"
  - "internal/areaengine/ruleset.go, the rule on the hub's creel directory: how wide is it compared with its stated intent (the creel daemon makes its socket there and removes a stale one), and does _lym/landing/summary.md state that width accurately?"
  - "internal/areacli/geometry.go, hostInputs, and the grant list file named by grantsFile in internal/areacli/hub.go: can any write grant that passes CheckWrites let the area rewrite a host file that its next start reads?"
---
