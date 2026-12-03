---
round: 1
focus:
  - "Autonomy click path (internal/beamcli/autonomytoggle.go, composeAutonomyClickCommand, bindings.go): which worktree does a click read and write when @lym_orch_dir is empty, stale or fails to change directory, and do the level read (hubgeom.Autonomy) and the `lym config beam --set` write in the anchor address the same setting, with the commit the board entry asks for?"
  - "Autonomy step failure and concurrency behaviour: what happens on a slow or failing config write, repeated clicks, or an unreadable current level, and does the message on the clicking client's bar match what was written?"
  - "Autonomy bar rendering (bar.go, composeAutonomyStateCommand): do the format expansion, quoting of the orch directory and binary path, the shown/lit conditions and the click range behave as the doc comments say in prime, beam and task sessions, and are the new options unset when their lines cannot be composed?"
  - "Test cut in internal/reedengine: for the removed real-tmux tests (namerepair, listreconcile, serverpanes, attach, generation, bindings, follow, windowtarget), does a tier-0 row or a surviving real step still check each rule, is any assertion removed or widened without a Loosened-Check trailer, and do the fake-tmux rows assert independent values?"
  - "Test cut in internal/reedcli: do the merged smoke, teardown, watchdog and placement steps still check what their names and doc comments state, including the waits on discovery listings that replace fixed sleeps, and do shared sessions or parallel revive subtests leak state between steps?"
  - "Shape of the cut against the board entry: do both packages end with a few broad flow tests through the exported API and corner rules in pure tier-0 parts, and do the new tier-0 tests follow the rubric's test-economy rules?"
  - "Measurements and claims in _lym/landing/summary.md against the added decision entry: before-side commit, run counts, rerun and check run, the load across sides, the budget-exemption conclusion and its report, and the list of behaviours the deleted tests pinned."
  - "Repository rules for this kind of change: do the docs and PATTERN entries that govern a new status-bar button, new hidden verbs and test restructuring need changes in this diff, and does the Merge danger call cover the new server-global options and the config write?"
---

Seed focus from the decision record, the commit list, the change description and the non-test diff.
