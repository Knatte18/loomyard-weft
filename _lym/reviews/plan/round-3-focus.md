---
round: 3
focus:
  - "Cards `_lym/plan/09-root-cut.md`, `14-claude-cut.md`, `20-codex-cut.md` and the Deletion by report bullet of `_lym/plan/00-overview.md`: by what rule is a test chosen for deletion, and what check shows that no deleted test was the only holder of a rule? Read `renderPackage` in `cmd/testtiming/redundancy.go` for what the report prints, weigh the rule against `PATTERN-test-speed`, and ask whether each card's deletion bar stays reachable under it."
  - "Card 5, the fork-audit rows: can each row run as written? Read `checkRequirementsAtStart` in `requires.go` against the fake engines the rows use (`fakeEngine`, `bareEngine`, `supportingEngine`) for a `ForkSubagents` spec. Also check whether cards 5 and 7 read the run dir, `SessionState` or the run record after a Done, given that `finalize` removes the run dir unless `Spec.KeepPane` is set."
  - "Card 13: does every command run and branch of the tests it replaces have a stated home or a reasoned drop? Read the replaced files whole, including `TestStandingDenies_RenderedCommandsGrepThePayload` (read-only edit deny, subagent worktree-isolation deny), the `creelOpenStopHookCommand` rows, the env file's windows-form and unset or empty `PATH` rows, and the turn-hook exit-status cases. Check the reason it gives for a `!windows` constraint against the build constraints of `hookcmd_integration_test.go`, `statusline_integration_test.go` and `envfile_integration_test.go`."
  - "Cards 19 and 20: can the process count the acceptance demands (D5) be met by the rows card 19 prescribes over `installedGuards`, compared with the commands the replaced tests start through `execkit` in `codexengine`?"
  - "Card 6: can the gate entry states and attempts it asserts be read from `RunState` or the run record after a Done?"
  - "Card 11: which sliced-read row is the one that fires, and does some test still cover the earlier-message scan in `sliceBreach`?"
  - "Card 16: does the row that reaches the bound of `awaitRollout`, `LineRangeReadWithoutItsItemAtTheBoundIsSilent`, stay?"
---

The first entry covers the text the pending fix changes.
The others name places in the plan that a review limited to changed text would not reach.
