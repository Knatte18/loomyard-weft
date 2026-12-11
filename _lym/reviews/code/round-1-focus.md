---
round: 1
focus:
  - "Spawn enumeration: walk every non-test caller of `proc.Detach` and `proc.DetachBreakaway` (and any detached start that bypasses them), and settle for each whether a tented agent's lym verb can reach it and whether what it starts is a hub daemon the goal covers. Include the Slack relay (`internal/slackengine/start.go`), the reed watchdog and tmux server starts (`internal/reedengine`), the board server (`internal/boardcli/serveopen.go`), the fabric detached push and the other pushers, and the starts under `areacli`, `orchcli`, `loomcli`, `shedverbs`, `battencli`, `fronttask` and `driftengine`."
  - "Session marking coverage: find every path that starts an agent session inside tenter, including resume, restart and operator launches, and settle whether each carries `LYM_TENTED`. Check whether anything parses, matches or compares the launch line or argv that now begins with `env`."
  - "Mark inheritance: follow `LYM_TENTED` from a tented session into the processes it starts, such as gate tier runs, test binaries, nested tenter starts and tmux servers. Settle whether the mark ever reaches a process that runs outside the tent, and whether the commit message's statement that code runs such as gate tiers are not marked holds. Also check whether tests that expect a spawn still hold when run from a marked session."
  - "Reliance on the dobby's tick: settle whether the tick really starts every pusher the tented path now skips (the board pusher through `boardengine.SpawnSync` included), and what happens, and what the caller is told, when no dobby runs. Check callers of `SpawnSync` and the runpusher start that treat a nil or false answer as started."
  - "Way forward and refusal sites: for each of the creel daemon, dobby, farm listener and farm start, check that `lym beam start` from a host shell actually starts that daemon. Check that `startFarmInBackground`'s new refusal, which runs before the listener-state read, refuses only when a start would have happened, and that callers handle it as the commit message says."
  - "Descriptions against code: compare the changed comments, package docs, `PATTERN-closed-area` text and its named holding tests, and the two commit messages (including the Root-Cause line) with what the code does, including headers and docs elsewhere that describe these spawns and were not updated."
---

Seed focus for round 1.
The decision record carries only the goal, with its other sections empty, and the run has no plan, so the goal text is the answer key for scope.
