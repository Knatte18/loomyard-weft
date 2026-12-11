---
round: 1
focus:
  - "Which strands reach the new wrap (internal/reedengine/lock.go revivalCmd, internal/shuttleengine/tenter.go RevivalWrap): list every kind of line stored in reed.json, including lym programs, drivers, orch strands, plain shells and empty lines, and settle for each whether running it inside tenter on revival matches what its fresh launch did and whether it still works there."
  - "Which paths replay a stored line: check every reedengine.New caller and every route into Resume or the AddStrandUnless relaunch (including orchengine and any boot or revive path outside the three changed callers) and settle whether each one that can replay installs SetRevival."
  - "Steps after the session in an opened session's line (end marker, `lym reed remove --detach`, trailing `exit`) now run inside tenter: check them against the tenter policy and layers (file writes, tmux socket, process visibility, environment such as LYM_STRAND_NAME) and settle whether they still take effect."
  - "Hostile reed.json content: trace revivalLine, lineInTenter (including how it splits off the trailing exit) and launchStrandLocked's way of typing the line into the pane, and settle whether any stored cmd or resumeCmd (comments, newlines, control characters, unbalanced quotes, operators before `exit`) or any other stored strand field can make something run outside tenter."
  - "Order of the rewrites: orchengine.RevivalFilter runs on the stored line while it is still wrapped and quoted; settle whether it still matches and edits what it is meant to, and whether Unwrap's `inner + tail` round-trips every shape Confinement.Line, LineWithEnv and the fresh launch write, including env prefixes and the non-POSIX dialect revivalLine can be given."
  - "Tests against the goal: settle whether TestRevivalCmd, TestRevivalLine and TestUnwrap exercise lines as a real fresh launch writes them, and whether anything fails if a caller drops the wrap or a replay path bypasses launchRevivedLocked."
---

The decision record holds only the Goal; its Scope, Decisions and Acceptance criteria sections are empty.
Round 1 therefore measures scope against the Goal text.
