---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/accountrow.go and accountkeeper.go: does a launch resolve, check registration and login, and write the row as D5 and D6 state (fixed row on a dropped number refused with both ways forward, auto row on a dropped number re-picked, prime and beam fixed rows rewritten, auto rows kept)?"
  - "internal/shuttleengine/claudeengine/accountswitch.go: does SwitchAccount record the block for every account, switch only an auto row excluding the launched account with no fallback, and treat a non-numeric recorded account as none (D7, D9)?"
  - "internal/shuttleengine/claudeengine/accountenv.go: does default unset CLAUDE_CONFIG_DIR even when env.vars sets it, and does a number export the expanded ~/.claude-account<n>; does the status line get added for every account and record default's reading (added entry 'Every session shows the account line')?"
  - "internal/shuttleengine/claudeengine/accountverbs.go and internal/claudecli/cli.go: do account set and show refuse in the prime, in a beam worktree and for a session whose strand name carries a slug, each naming its way forward, and does set refuse an unregistered number naming lym config claude --layer machine (D10)?"
  - "internal/dobbyengine/tasksetting.go and internal/beamsetting/beamsetting.go: does LookupAccount skip a task's own worktree files, does the hub default beam.yaml refuse beam.account, and does checkTaskSetting accept default, auto and positive integers as YAML integer or text and refuse 0 and non-numeric text (D3)?"
  - "internal/hubgeom/engineworktree.go and internal/shuttleengine/worktree.go: does EngineWorktree hand the engine the resolved beam.account and its source, with claudeengine never reading the board (D7)?"
  - "Scope against the decision record: the diff does not touch the usage-limit wait (D9's run-loop wait and deadline extensions), the retired-keys-read-as-absent-with-warning entry, or board-write refusal of unregistered numbers; check whether each is in this part's Delivers line before treating its absence as a gap, and whether the old claude keys still refuse a launch."
  - "Test economy and loosened checks in accountrow_test.go, accountkeeper_test.go, accountswitch_test.go, accountverbs_test.go and tasksetting_test.go: any duplicated coverage, tautological expected values, or weakened assertions in tests that existed at the review base."
---

Seed focus from the decision record's Delivers line and acceptance criteria; the diff touches the account engine, the setting lookup and the CLI verbs.
