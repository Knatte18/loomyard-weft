---
round: 1
focus:
  - "Queue cell (`startPlacesOf` and `queueCell` in `internal/boardengine/render.go`): settle whether the number matches the order runs are in fact started in, and whether `unmetDependencies` matches what holds a released task from starting. Compare with the consumers of `QueueOrder`, `ParentBeam` and the dependency checks, across beams, nested non-beam projects, priorities and done or running tasks."
  - "Config-write re-render (`refreshBoardAfterWrite`, `writtenKeys`, `touchesBoardSetting` in `internal/configcli`): enumerate every `lym config` path that can write a shown value and settle whether each one re-renders, in any layer, `reconcile` and any other writing subcommand included. Check that the CLI's module and key arguments line up with `hubgeom.BoardSettingKeys`."
  - "Same re-render path: settle what `board.Rerender()` does from a non-prime worktree or an agent session (board lock, commit, push, replay), and whether a failure, block or extra stdout output there can leave the config write anything other than standing with a warning."
  - "`readMaxRuns` in `internal/hubgeom/beammodes.go`: settle whether the value and its bold-or-inherited source agree with how `beam.max_runs` resolves for that worktree, for the root and a beam, with hub, tracked, local and machine files. Check which files `configengine.TopLevelValue` reads when given only `Anchor`, and what an inherited value is labelled as."
  - "Per-cell failure isolation (`BeamModes`, `readBeamSettings`, `readDesktopPlacement`, `readBeamMode`): settle whether any single failed read still drops a beam's whole row or the whole section, such as an origin or landing record read, and whether a dropped beam is then shown with an accurate reason. Check the unread handling of an unrecognised autonomy or window value."
  - "Mode lines and the Settings table (`modeLines`, `settingsSection`, `openBeams` in `internal/boardengine/beammodes.go`): compare with the amended entry for rows, row order and what README sections and project files each keep, including an open beam the reader leaves out, a done beam, and a beam nested under a plain project."
  - "Test coverage: for each behaviour the diff adds (held and numbered Queue cells, Settings rendering and unread cells, editor and menu re-render, per-cell failure), settle whether a test covers it. Check the `Loosened-Check:` trailer's stated cause against the rubric's measured-cause requirement."
  - "Check the claims in `_lym/landing/summary.md` against the diff, its Queue column examples and its `## Merge danger` door and blast radius included."
---

Round 1 has no earlier findings, so the focus follows the two asks of the amended entry:
the Queue column, and the Settings section with its re-render on config writes.
The entries name questions to settle and state no verdict.
