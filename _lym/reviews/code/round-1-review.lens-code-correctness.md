```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each branch and error path the diff adds or changes in `internal/configcli/configcli_integration_test.go`, I traced one concrete case through the code.

**Cases run**

1. **Re-render step: setup (lines 839–849).**
   - `InstallBeamModeReader` gets a nil reset in `t.Cleanup`, and that reset runs even when a row stops the step with `Fatalf`.
   - The three `t.Setenv` calls revert when the step ends, so the Seed-Child step gets the flow's own values back.
   - `readme` is `boardDir/cfg.Readme`. `boardDir` is `fabriclayout.BoardDir(h.Location.HubPath)` (line 68), the same path the deleted test used. `page` sits beside `readme`, also as before.
   - A failing `LoadConfig` ends the step with `Fatalf`.
   - Correct.
2. **Does earlier state blur any row?** Whether the board re-renders is decided by key name alone: `touchesBoardSetting` (configcli.go:877–889) checks the written key's top level against `hubgeom.BoardSettingKeys()` (beammodes.go:39–51). Layer values from earlier steps cannot change that decision. Each row deletes the README and the autonomy page before its write.
   - Case: the machine gate file still holds `slots: 1` from the reconcile step (line 462). Row `slots=3` touches the shown key `slots`, so the board renders. Row `--unset slots` renders too.
   - Case: `window_wait_ms` and `board_tidy_every` are not shown keys, so nothing renders, and the stat finds no README.
   - Correct for all ten rows.
3. **Autonomy page row (`wantPage "operator (set in "`).** I checked whether an earlier step's override could already put that text on the page, which would make the check pass without the new write.
   - The page renders only the root's table (`renderAutonomyPage`, autonomypage.go:25–53).
   - Earlier steps put no `queue-move@halts` override in the root's layers:
     - the guard rows' worktree-layer write lands in the pair, not the root;
     - the default-layer write was refused;
     - the seeded `autonomy_cells` row restores its file on cleanup (lines 208–221).
   - So only this row's write can produce the text. Correct.
4. **Row failure path.** A non-zero exit calls `Fatalf`, which ends this step. The cleanup resets the beam mode reader and the env reverts. The Seed-Child step still runs, as it does after any other failed step, because the flow's steps are not chained through `if !t.Run`. Nothing is left inconsistent. Correct.
5. **Row checks.** A failed render only logs a warning (configcli.go:869–871). A row that wants a render still fails on the stat, so a failure cannot hide there. A row that wants no render passes for a broken render too, exactly as it did in the deleted test. Correct.
6. **profiles.yaml restore in the retired-keys step (lines 700–711).**
   - Case: `ReadFile` fails. `Fatalf` fires before anything is planted, so there is nothing to restore. Correct.
   - Case: the step passes. The cleanup is registered before the plant and puts the original bytes back after the step's checks. `runprofile.Load` at line 746 still reads the planted retired-keys profile, so the step's checks are as strong as before.
   - The apply does not rewrite profiles.yaml: line 741 asserts the file is unchanged byte for byte. The reconcile commit therefore cannot carry it, and restoring the original bytes leaves the tracked file matching HEAD.
   - A failed restore is reported through `t.Errorf`. Correct.
7. **Step order.** The step sits before the Seed-Child step. That step sets `BOARD_SKIP_GIT=1` and does not need a clean Bolt checkout, so the untracked README and autonomy page left behind cannot break it. Correct.

**Findings**

None for this lens.

Outside this lens, one sentence for the handler: with `FABRIC_SKIP_GIT=1`, the step's hub-wide `profiles` and `board` default-layer writes probably also leave uncommitted changes to tracked files in the Bolt checkout. I did not confirm this. The step comment at lines 836–837 mentions only the untracked rendered files.

**Tool calls**

1. Read configcli.go:877–901, the rest of `touchesBoardSetting`: the manifest's read stopped at line 879.
2. Grepped `hubgeom.BoardSettingKeys`, the shown-key table: the manifest did not hold it.
3. Grepped boardengine for the source of the "set in" text and the autonomy page files, to judge whether the pair's override could reach the page.
4. Grepped autonomypage.go for its functions and sources, for the same question.
5. Read autonomypage.go:19–54 (`renderAutonomyPage`), to confirm the page shows only the root's table.

I created no throwaway repository.
