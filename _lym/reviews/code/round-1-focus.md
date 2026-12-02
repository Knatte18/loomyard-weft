---
round: 1
focus:
  - "internal/gatecli/farmroute.go, farmchoice.go, run.go, detachfront.go: does each of auto, local and farm place a tier run as the Design says, including `local` never asking the farm or starting its listener, `farm` pinning to the farm slot wait and falling back to this machine when no farm is connected, and `auto` leaving today's expected-finish choice unchanged?"
  - "internal/gateslot/chooser.go: does the pinned-machine path of ChooseMachine keep the chooser's invariants for the unpinned path, and what happens when the pinned machine disappears while a call waits?"
  - "internal/beamsetting/beamsetting.go, internal/dobbyengine/config.go, tasksetting.go, template.yaml: is the host setting inherited task, then project, then P0 with `auto` as the hub default, as `beam.pull_request` and `account` are, with no value meaning inherit; is an unreadable or invalid value handled without failing the gate?"
  - "internal/gatecli/cli.go: is `--host` parsed and validated, does it override the setting for one call only, and is there no per-gate key?"
  - "Docs and PATTERN: do internal/gatecli/doc.go, internal/dobbyengine/doc.go and pattern/PATTERN-config-layers.md describe the setting as the diff implements it, and do any name the tooling that wrote the change?"
  - "Test economy in farmroute_test.go, chooser_test.go and config_test.go: do the new or changed tests duplicate each other, or assert something computed the way the code computes it?"
---

The record holds only the Goal entry, so the Design section of the board entry is the measuring stick.
