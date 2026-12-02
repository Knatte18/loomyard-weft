---
round: 1
focus:
  - "internal/gatecli/farmroute.go farmRoute: does `e.request.host == beamsetting.GateHostFarm` read the call's own --host flag and not the resolved beam.gate_host setting, and can any path (a --host value other than farm, an inherited or placed run, a flag spelled with different case) make a farm: false tier go or stay wrongly?"
  - "Scope against the Goal: it asks that this hub sets farm: false on tier0 and tier1. Does the diff or the hub's gate config the repository holds make that change, or is it left out, and is the omission licensed by anything?"
  - "internal/gateslot/tiers.go decodeTier and tierFile: is the new `farm` key accepted everywhere a tier is read or written, such as the strict-key checks, the whole-tier `--set` path, the dotted-path single-key set, the config printout and any other code that copies or lists Tier fields? Does a missing consumer silently drop NoFarm?"
  - "Docs the change requires: internal/gateslot/template.yaml, both doc.go files and any other spec or doc that lists the tier keys or the farm routing conditions. Does each land in the diff and agree with the code, including the template's reworded `More keys` sentence?"
  - "internal/gatecli/farmroute_test.go and internal/gateslot/config_test.go: do the new table rows check what their names say, and is the coverage proportionate under the test-economy rule, with no duplicated case?"
  - "Merge danger: the diff adds a config key that the gate config reader parses. Does it change what any existing setting means, or the format another binary reads, and does the change description's door and blast radius match?"
---

Seed focus for round 1, set from the decision record's Goal and the committed diff over the review range.
