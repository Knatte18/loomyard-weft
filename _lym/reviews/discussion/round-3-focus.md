---
round: 3
focus:
  - "D2's comparison of the worktree root and the scratch directory: settle which writes it takes while a session lives, checked against lym's own writers under `<anchor>/.lym` (`verifytree.Dir`, reedengine's `stateDir`, the shuttle root's run-end stamp, `archiveStaleReport` under `loomengine.LoomScratchDir`), and what bound it states for agent writes it leaves out."
  - "D2 and D4 on hook invocations: settle how the recorder takes a snapshot at a captured hook, how hooks keep their order, and whether a replayed hook fires before or after the file writes and transcript writes its snapshot first shows (the after-edit hook's content hash through `RecordEdit`, the Stop hook's turn-end readings)."
  - "D3 and D4 on the single time base: settle which clock stamps each record `watchEditLoops` (`internal/shuttleengine/editloop.go`) and the events-file readers consume during replay, including `Claude.now` in `internal/shuttleengine/claudeengine/editrecord.go` and `recordingCommand`'s `date` in `claudeengine/settings.go`, and whether the Scope lines and `tier0` criteria match."
  - "D6 and D7 on the landingshed scenarios: settle whether the fixture fixes everything a replay depends on, including the row name carried in report paths (`internal/landingshed/fixreview.go`), `fixer-fixed`'s gate file and edit against `FixCap.Exceeded` (`internal/landingshed/fixcap.go`) and `landing.finalize_fix_max_lines`, and the fix-review rows' own `recordFixerChange` change against D6's one-fixture rule."
  - "The Constraints' secret refusal: settle whether its match covers each secret in every form and every recorded byte, including a single token from the credentials file or an account environment variable quoted in escaped form inside a transcript line or hook payload."
---

Each entry covers a mechanism whose round-1 fix left part of it open.
