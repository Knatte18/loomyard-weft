---
round: 2
focus:
  - "internal/boardengine: does any production code still call `Board.ClearProjectRunStatus`, or does only a test reach it?"
  - "internal/loomengine/config.go `ConfigSpec`: does a pair's local loom file, or a run_settings or profile block, holding a removed `split.*` key still validate through `ValidateLocal` as its former category allowed, and do the change description and commit messages describe that behaviour correctly?"
  - "internal/configsync: does a test drive a hub `profiles.yaml` with a tuned `arras` block and `defaults.arras` through `ReconcileHubWideAt` to a file that loads, and does the `testdata/profiles-flat.yaml` fixture still record the template as it stood before the key move?"
  - "`_lym/landing/summary.md` `## Merge danger`: does the blast radius word cover the hub-wide `profiles.yaml` reinterpretation, board run lock and record upsert changes, and batten start guard and cleanup changes?"
  - "internal/loomcli/decision.go `raddleFilingRefusal` and `decisionDeps`: does any branch or seam still detect a family filing that the change removes?"
---
