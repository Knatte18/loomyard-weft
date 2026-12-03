---
round: 2
focus:
  - "In internal/reedengine, check whether any tier-0 test answers the fake tmux with a hand-written listing of something real tmux answers (window, pane, follow and list-clients listings, marker answers) in serverpanes_test.go, windowtarget_test.go, listreconcile_test.go, namerepair_test.go, generation_test.go, follow_test.go, attach_test.go and bindings_test.go. Settle whether PATTERN-test-stand-ins is met, and whether the decisions those rows test sit in a pure function over reedengine's own types."
  - "In internal/reedcli, check the smoke_warmpath_test.go unreadable-state step and the smoke_coldstart_test.go cold-add step against the review base. Settle whether any assertion on the error wording was narrowed or removed without a Loosened-Check trailer in the range, and whether any comment points at a test that does not pin that wording."
  - "In internal/beamcli/autonomytoggle.go, check what a test pins about the toggle's write: the worktree it runs in, the key and value it sets, and the level read back. Settle whether a wrong write would fail a test."
  - "In internal/reedengine/panebin.go and panebin_test.go, check whether composeAutonomyClickCommand and composeAutonomyStateCommand have literal expected lines in both dialects, and whether the click line enters the orch directory option and not the button directory option."
  - "In internal/beamcli/autonomytoggle.go, check how the step behaves when the cd into the orch directory fails, when a local-layer beam.autonomy overrides the worktree file, and when two clicks run at once; also how the bar job behaves when the level read fails."
  - "In _lym/landing/summary.md, check each claim against the diff: the before side of the Measurements table, the check run and rerun report, the package_budget_exempt outcome, the tests the deleted cases leave unpinned, and the Merge danger lines."
  - "In docs/overview.md, internal/reedengine/buttonrow.go, internal/reedengine/slacktoggle.go, internal/reedengine/bindings.go and internal/testkit/tmuxrec/testdata, check whether text that describes the toggles, the beam verb list or the recorded status line still matches the autonomy toggle the diff adds."
---

The focus names the surfaces the first round touched.
