verdict: fixed

## Parent changes

- 1e13a238d `lym machine setup` installs what is missing after a yes at a terminal (internal/machinesetup, internal/machinecli setup verb and docs): no decision of the record covers setup; the merged machinecli keeps the release `key` and `trust` verbs of D3 beside it, and the tree builds and passes. No conflict.
- d9c0253a0 holds a driver run's or intake agent's notes from triage until it ends (dobby, beamcli, boardengine): outside the record's packages and decisions. No conflict.
- f903fedf9 lets the dobby file a task from a recurring note each period (boardengine recur, dobbyengine, boardcli, docs): outside the record's packages and decisions; its ratchet tightening of boardcli/cli.go and boardengine/store.go in cmd/lym/filelength_test.go touches no file of this task. No conflict.
- 5873bc568 creel carries a tented sender's mail to its own hub's orch (creelengine tenting, PATTERN-agent-addressing, PATTERN-tent-exits): touches no release, pin, listener or deploy path of D1 to D7. No conflict.

## Fixes

- 48e63b160 fixes TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet: internal/gatecli/doc.go was at 1001 lines, past the 1000-line cap, after the branch's own replace-listener paragraph; that paragraph's two sentences on ending and starting a listener are now one, and the file is at 1000 lines.
- a8809ef45 fixes TestTierTags_OneTierPerTestFile: each top-level test in internal/lymrelease called t.Parallel before tiergate.Require; tiergate.Require(t, 0) now opens each of them. The parent-align gate passes, with both guards shown as PASS in the tier0 log.
