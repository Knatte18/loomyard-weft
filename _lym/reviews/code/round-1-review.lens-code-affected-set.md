```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, the set each change in `96e4f40f..HEAD` forces outside its own lines.

**Affected set, per change**

1. **`env.Setting` is now `rowSettings(location, slug, locateTask)`, and `batten.open_window` reads false for a root-driven beam.**
   - Readers of the switch:
     - The Open-Window entry gate (`internal/shedbuild/entrygate.go`, `evaluate`) is covered.
     - `reopenWindow` through `battenSwitch` (`internal/battencli/window.go:82`) is covered.
     - `windowClosed` and the Seed-IDE, Open-IDE and Close-Window gates read other keys, so their path is unchanged.
     - The open-window command itself is read through `env.ExecutableSetting`, which is unchanged.
   - Callers that reach it from another process:
     - Every `lym batten run` the dobby spawns goes through `wire`, so full passes and `ResumePass` are covered.
     - Continue passes and `--no-reopen` skip the reopening, as before.
   - Other window openers:
     - `lym machine start` opens windows only for worktrees `lym beam start` reports started, and `OwnedWorktrees` leaves root-driven beams out (`internal/dobbyengine/start.go`).
     - `lym reed window` and the hub view's `open-pane` action are explicit requests and never read this switch.
   - The gate's recorded skip reason: not covered, see finding 1.
2. **`hubgeom.RootDriven` gains a caller.** Its signature and behaviour are unchanged. An absent board reads as an empty list, so fixtures with no board still reach the layers.
3. **The new constant `openWindowKey`.** Both production reads of the key in `battencli` use it. The spec key in `internal/battenshed/config.go` was already a literal there and is unchanged.
4. **`template.yaml` comment.**
   - The key, default and category are unchanged.
   - `configreg` reads the same shape.
   - `writeBoardBattenCommands` matches only lines starting with a command key and `: `, so it is unaffected.
5. **`wire.go` shrinks.** The ratchet entry is 1764, which matches the file's line count. `configreg` and `fabricengine` are still used there.
6. **Existing tests.**
   - `TestWire_MarkerAndReportSeamsRefuseAnAbsentTaskWorktree` wires no board, so its refusal assertion still holds.
   - `TestBattenPreRun_ReopensTheWindowWithNoClientAttached` sets its own `Setting`.
   - The `lifecycle_integration_test.go` command-row steps read the switch through the task's layers, and nothing I read marks their slugs root-driven.
7. **Docs and help.**
   - Covered: `docs/overview.md:2209-2212`, the `internal/battenshed/doc.go` Command rows passage, and the template comment.
   - Still true: `docs/overview.md:2281-2282`, read with the exception stated at line 2211.
   - The `run` help in `internal/battencli/cli.go` says only that each row runs when its gate is on, and points to the battenshed package doc.
   - `README.md:156` and `internal/heddleengine/glossary.md:50` describe who drives the beam and say nothing about windows.
8. **Rule documents.**
   - `PATTERN-owner-machine.md:74` mentions only the continue pass's skipped re-run and stays true.
   - No PATTERN change is declared, and I found no entry that describes when the window opens.
   - No stencil is changed.
9. **Commit message.** It carries a `Root-Cause:` trailer naming the lookup the diff replaces. I found no unexplained departure: the board entry offers skipping the window as one of its two ideas.

**Findings**

1. **NIT, class `consistency`, `internal/battencli/window.go:41-43`**
   - Summary: the skipped Open-Window row records the reason `batten.open_window = false` for a root-driven beam, even when every config layer holds `true`.
   - Effect: a reader of the run's status history who then checks `lym config batten --resolved` sees a contradicting value, and nothing in the reason names the root-driven rule.
   - Evidence: `internal/shedbuild/entrygate.go`, `evaluate`, forms the reason as `operand = value`. `internal/shedengine/status.go:126` documents that text as the skipped entry's reason.
   - Mitigation: the template comment, the package doc and the overview all state the exception. The behaviour itself is correct.

No other member of the set is left wrong.

**Tool calls (4 of 6)**

1. Grep for window and reopen wording in help, stencils, docs and patterns. My context held only the `open_window` and `reed window` matches.
2. Grep for files naming root-driven beams and for readers of the batten template. My context held only the Go identifiers and the overview lines.
3. Read the batten CLI help, the README, glossary and beam doc lines, and `writeBoardBattenCommands`. The first two greps pointed to them and the manifest lacked them.
4. Grep for where the entry gate's reason is recorded. The manifest stopped at `entrygate.go`.

I created no throwaway repository.
