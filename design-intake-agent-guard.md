# An intake agent started by lym board intake start, issue author trust, and a board guard and outsider mark for the intake strand

`intake-agent-guard` · Task · feature, board, git, shuttle, stencil, orch, cwd · draft

Decision record: [Sketch](decision-intake-agent-guard.md)

Depends on: [`project-lanes`](design-project-lanes.md), [`account-letters`](design-account-letters.md)

Filed from the Sketch `intake-under-full-autonomy`.

Takes: The hub's issues through internal/hubissues and githubclient's token; the board's write section and its task-creation check (internal/boardengine/taskguard.go, board.go); the board-tidy agent's start through shuttle (internal/dobbyengine/tidy.go, beamcli's runnerAgentShuttle) as the model for the intake agent's launch; the intake verbs in internal/boardcli/intake.go and internal/boardengine/intake.go.
Delivers: D1's reads, which D5's marks need: hubissues gains each issue's and comment's author login, the token's own login from GET /user through githubclient, and a trust verdict from a fresh read, an author that does not read making the issue untrusted; dobby-intake-triage lists D1 and builds its use in the dobby. D2 whole: internal/intakeagent with its record under the prime's .lym/beam/ named in internal/lymdirs and written under a lock (strand GUID, full agent name, start time, report path, starter, and the listing's issues with their untrusted flags), its start through shuttle as role intake with a 30-minute timeout extended by usage-limit waits and the nearest live orch as parent, its agentconfig role entry, its stencil under contracts/stencils/beam carrying the four outcomes, the refused-fold-imported-as-new-note rule and the done line, the conclude calls the dobby drives (stop the strand, read the report, clear the record), and lym board intake start over every open issue with its live-strand and owner-machine refusals; contracts/orchrole/role-intake.md keeps only the orch's part. D5 whole: the intake-strand guard in the write section beside checkTaskCreation, judging Config.StrandName against the record, with each refusal's way forward; list and import from the strand writing their verdicts into the record before any issue text prints or the board is written; GitHub reads before the write lock; the outsider_text field set by import, by intake-strand writes and by merge, no verb clearing it and no payload setting it, sticky in replayFields.
Exports: intakeagent's record read, its start taking an issue list and a starter, and its conclude call, which dobby-intake-triage drives; hubissues' trust verdict per issue, which the dobby's listing reads; the outsider_text field, which the dobby's triage reads.

The part changes these packages:

- internal/hubissues (about 160 changed lines)
- internal/githubclient (about 50 changed lines)
- internal/intakeagent (about 450 changed lines)
- internal/boardcli (about 280 changed lines)
- internal/boardengine (about 380 changed lines)
- internal/agentconfig (about 20 changed lines)
- internal/lymdirs (about 5 changed lines)
- contracts/stencils/beam (about 90 changed lines)
- contracts/orchrole (about 40 changed lines)
