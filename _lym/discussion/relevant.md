# Relevant code

- `internal/dobbyengine/tidy.go` `AgentShuttle`, `TidyPrompt`, `TidySpec`, `tidyStep`, `spawnTidy`, `settleTidy` — the dobby-spawned agent shape the intake agent follows
- `internal/hubissues/hubissues.go` `Issue`, `IssueComment`, `ListOpenIssues`, `ListIssueComments` — gains issue and comment authors and the token's login
- `contracts/orchrole/role-intake.md` — the intake outcome rules that move into the intake stencil
- `contracts/orchrole/role-autonomy.md` — Full autonomy gains the triage rule and the why rule
- `plugins/ly/skills/board-policy/SKILL.md` — Tasks section gains the full-autonomy exception
- `internal/boardengine/beammodes.go` `hubSettingsTable` — gains the intake row
- `internal/boardengine/sync.go` `PusherSync`, `commitDirty` — commits Bolt's whole tree under the board's write lock, carrying the event file
- `internal/fabricengine/boltreplay.go` `BoltReplayer`, `RegisterBoltReplayer` — the replayer seam the event file registers on
- `internal/heddleengine/replayer.go` — a Bolt file's replayer to model the event replayer on
- `internal/dobbyengine/passes.go` `logLine` — the dobby's own log lines, beside which the dobby writes events
- `internal/beamcli/dobbydeps.go` `runnerAgentShuttle` — board-tidy's shuttle and notice wiring, the head start for the intake agent's spawn and notices
- `internal/boardengine/board.go` — the board's write section, which holds the board's write lock the event append shares
