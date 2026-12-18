The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/board-triage-start-verb/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/dobbyengine.TestTriageAgent/AnOlderBuildsRecords/AnAgentTheStateRecordKeepsIsConcludedFromThatEntry:
internal/dobbyengine/triageagent_test.go:651: posts [{line:[dobby triage-agent] the triage agent settled its line: tasks made: `alpha` (`alpha`); notes skipped: none; notes waiting: none; notes gone: none: alpha alone level:full}], seen []; want one settle line and alpha seen: true

github.com/Knatte18/loomyard/internal/boardcli.TestPayloadUse_MatchesDeclaredKeys/every_payload_command_has_a_row:
internal/boardcli/payload_test.go:79: board triage start spells a payload in Use "start {notes, sweep?, level?}" but has no row in this test

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
