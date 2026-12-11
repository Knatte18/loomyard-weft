---
round: 2
focus:
  - "internal/loomcli/brokerrun.go runBrokered, runBrokeredWebster and runBrokeredLoomStep: settle whether each kind that judges a gate records its verdict in the RunResult it writes (field GateVerdict), or whether the field was removed from RunResult and TestRunFiles with the verdict kept in Answer, and whether a broker-run test asserts the verdict for a kind."
  - "internal/loomcli/brokerrun.go requireTentedRelaunch and internal/loomcli/arm.go armAt: settle whether an ungated start, a replay and an account relaunch in a worktree seeded with a non-loom recipe still reach the tenter check without being refused by refuseUnservedRecipe, and whether a test covers that path."
  - "internal/strandbroker/handlerfacts.go brokeredRuns, internal/strandbroker/handlereffects.go spawnRunner and internal/strandbroker/handler.go list and runDirOf: settle whether a failure from one run directory or one strand can still fail a whole verb, and whether any step that can fail without side effects runs after the runner is started and registered."
---

Focus targets the code touched by round 1's changes and the paths they leave open.
