---
round: 2
focus:
  - "Does every path that starts a shell in a closed area use the area's shell start line? Check the Selvage split in internal/reedengine/selvagepane.go, any other split or new-window call that passes a command, and the claim in the reedengine package doc."
  - "In internal/areacli/geometry.go resolvePathGrants, does the host-input check (CheckWrites) judge the same file Landlock grants, symbolic links included, and does its device exemption match what the CheckWrites doc names?"
  - "With a path_from_exec grant whose cut keeps no directory, what PATH does the area get? Check areaPathOf, the area's environment and the rc file writer."
  - "Do docs/area-contract.md, docs/overview.md's area paragraph, the areaengine package doc and the AreaPath doc comment name config keys in full and describe the grants, the PATH cut, the dropped LYM_ variables and the per-shell start as the code does?"
  - "Would a test fail if the host-shell area switch write dropped a hub's own grants or wrote the template's into the hub file, or if the area start stopped writing the machine id? See internal/areacli/cli_test.go and area_test.go."
---
