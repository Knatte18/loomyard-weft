---
round: 2
focus:
  - "internal/boardengine/board.go: Rerender and the RenderToDisk branch of boardCriticalSectionRollingBack — does a failed render reach the caller of Rerender as an error, so that `lym board rerender` (internal/boardcli/cli.go around line 440) and refreshBoardAfterWrite (internal/configcli/configcli.go around line 849) report it, while a write that saved still returns its result with a render warning?"
  - "Where the render warning goes after a saved write whose render failed (internal/boardengine/board.go around line 274): check that the place it reaches matches what the decision record now says, whether stderr through logger.Warn or a warning carried in the write reports and the board CLI's JSON `warning` key."
  - "Every place that tells a caller how to promote or convert a Sketch or raddle task — the promote help in internal/boardcli/cli.go (around lines 245-251), sketchRefusedNotice in internal/loomcli/wiring.go (around line 309), the web promote handler in internal/boardserve/write.go (around line 177) and contracts/orchrole/orch-role.md (around line 214) — does each offer a command or path the new raddle-wait rule (checkRaddleWaits) accepts, and do they agree on when a Sketch is promoted?"
  - "internal/boardengine/raddlefile.go's repoint of open dependents onto sink parts (around lines 227-234): can filing a raddle run's parts add a wait to an open raddle task and so be refused by checkRaddleWaits?"
---

Each entry names a site and the question to settle; none pre-states a verdict.
