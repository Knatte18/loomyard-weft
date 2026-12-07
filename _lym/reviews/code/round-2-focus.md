---
round: 2
focus:
  - "The tmux polling study's test (probe_linux_test.go, function nameRepairRead, in the study's folder under docs/research/) and the report's pane-title repair row: do the calls, their order and their count match what (*Engine).repairNames in internal/reedengine/namerepair.go runs under withTryOpLock?"
  - "The report's measurement table, its process counts, its Verdict figures and _lym/landing/summary.md: does every figure agree with the schedule the test now replays, and was it measured from that code, or does the report state how the replay differs?"
  - "The report and _lym/landing/summary.md on what tmux features the code already uses (-C, pipe-pane, wait-for, set-hook): does each claim hold against the code, including the set-hook in internal/reedengine/windowsize.go?"
  - "The report's psmux bullets on control-mode notifications and server-per-session behaviour: do they hold against psmux at commit 05764f18 (src/control.rs format_notification, src/server/shared/mod.rs)?"
---
