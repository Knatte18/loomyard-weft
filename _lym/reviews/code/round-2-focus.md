---
round: 2
focus:
  - "Sessions opened with lym shuttle open: Runner.Open (internal/shuttleengine/open.go) writes no run.json, while Claude's OpenLaunch writes account.json under .lym/shuttle-open/<token>/ and its launch and resume lines export that account's CLAUDE_CONFIG_DIR. Settle whether revivalTentAccount and codeRunTentAccount (internal/shuttleengine/tentaccount.go) now resolve such a session's own account rather than reader.NextTentAccount(), so the account_dir grant and the session's CLAUDE_CONFIG_DIR name the same account on an auto worktree, and whether TestTentAccount covers a revival and a code run of an opened session."
  - "Code-run account lookup in internal/shuttleengine/rundir.go (findRunningRunByStrandName): the Goal names reaching the session's run record through the strand's GUID and FindRun, while the lookup matches LYM_STRAND_NAME among running records, newest CreatedAt winning. Settle whether the code follows the Goal, or a recorded ruling accepts the name lookup, and in either case whether a running record a crashed driver left under a reused role name can still hand a code run a dead run's account."
  - "launchConfigDir in internal/shuttleengine/claudeengine calls refreshStaleReadings before choosing a row; settle whether NextTentAccount, used as a read on the confinement path, still sends usage requests and writes machine-wide usage records."
---

The first two entries carry the round's MEDIUM findings whose fixes change a contract or a decision; the third carries a LOW finding whose fix changes a function's interface. All three need fresh eyes on the new text.
