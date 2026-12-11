---
round: 1
focus:
  - "Mixed builds on one running hub server (internal/reedengine/windowsize.go, bindings.go, panebin.go): the status formats, click bindings and click lines are server-global while the `status` line count is per session. Settle what a session pinned by an older or newer build draws and what a click on it runs, now that the line count, the range names and the verb `autonomy-step` have all changed."
  - "Autonomy click path end to end (panebin.go composeAutonomyClickCommand, bindings.go autonomyButtonCondition, bar.go, beamcli/autonomytoggle.go): settle that `#{q:mouse_status_range}` reaches `autonomy-set` as the clicked button's word through the `#{E:...}` run-shell expansion, that each range name fits what tmux accepts for a user range, that the prefix match catches no other range, and which tests exercise this against a real tmux."
  - "setAutonomy's write-nothing branch (internal/beamcli/autonomytoggle.go): settle whether skipping on the effective level is right for every source that level can come from (inherited up the board chain, local override, legacy value, a refused or unreadable setting), and whether the message shown to the operator is true in each case."
  - "The fourth status line takes a terminal row from the panes: look for code, size or layout calculations, test fixtures, docs and comments that still assume three lines or that line 3 holds the action row, including files the diff did not touch, and check the changed comments and docs/overview.md against what the code now does."
  - "Test changes (internal/reedengine and internal/beamcli tests, the second commit, the tmuxrec testdata JSON): settle whether each changed or removed assertion still checks what its test name and comment claim, whether the recorded tmux sessions were produced consistently with the new pins, and whether the already-at-that-level case and an unknown button argument are covered."
---

The decision record holds only the goal, taken from the board entry with no interview; its scope, decision and acceptance sections are empty.
The `Idea` section is therefore the answer key: one button per level with the current one marked, a click setting that level at once, and the bar spread over two rows (given as an example split of buttons and status fields).
The bar already had more than one line before this change, so the reviewer should read the layout the diff chose against that wording.
