---
round: 1
focus:
  - "internal/reedengine/serverpanes.go SessionStrands and strandsWindowOf against the status read behind Engine.Status: does every condition that decides Live and PanePID there (window choice and its fallback order, own-window panes, dead panes, shell-only grace, platform branches, session or server identity checks against reused pane ids, an absent session or state) give the same answer from the listing?"
  - "internal/reedengine/serverpanes.go parseServerPanes and ListServerPanes: do the field splitting and line trimming hold for empty or unusual pane titles, commands and session names, and which tmux or socket failures become an empty listing (every strand dormant) where the status read would have failed, or the reverse?"
  - "internal/creelcli/delivery.go Strands: the listing is taken once and reused while later worktrees' reed state is read after it. What does a strand started, moved or revived in between read as, and what do creelengine's delivery and sweep do with a strand that reads not live?"
  - "internal/creelcli/delivery.go listServer: does one listing taken through one worktree's reed config and geometry cover every worktree (same socket and tmux binary, and a session name equal to the one each worktree's engine uses), and can a fault local to the first worktree fail or skip strands of the others?"
  - "internal/creelcli/delivery_test.go: skip-log rows and a DEBUG-count branch were removed. Check against the rubric's loosened-check rule whether another test still holds those assertions or a trailer names them, and whether the behaviour they covered (a directory removed during a later step, errWorktreeGone from a listing failure) is still reachable and covered."
  - "internal/testkit/tmuxrec: does checkListingAgrees fail when the listing and the strand table disagree or when the listing is missing, including for readings that carry Err, and do the regenerated recordings exercise live, dead and shell-only strands?"
  - "Scope and root cause against the board entry under Goal: does the diff remove the per-worktree tmux calls on both paths it names (pending mail and sweep), are other per-worktree status calls left on those paths, does the commit range need a Root-Cause trailer, and is the claudeengine sessionname_test.go change licensed?"
  - "_lym/landing/summary.md and the repository's docs and PATTERN.md: check each claim (call counts, same rules as Status, regenerated recordings, performance wording, merge danger door and blast radius) against the diff, and look for docs, comments or a quoted measured figure (docs/research/hub-services-cpu-profile.md) that still describe the per-worktree status listing."
---

Seed focus for round 1.
The decision record's sections below `## Goal` are empty, so the board entry is the whole answer key.
