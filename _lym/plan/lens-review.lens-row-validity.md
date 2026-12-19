```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. I checked whether each planned row reaches the branch it claims and fails when the code is wrong, and whether each new test is admitted.

**Findings**

1. **BLOCKING, card 12: the hostile-git test cannot call `t.Parallel()`.**
   - The card has `TestHostileGit_RunsNoPlantedCodeAndIsNoQuarryOutage` call `t.Parallel()` "since the stand-in shapes set `PATH` only for the exec they start".
   - The stand-in rows set the variable with `t.Setenv("PATH", bin)` (`internal/planglyph/delta_integration_test.go:126`). The test's own doc says "It is serial: it replaces PATH" (`:75`).
   - `Delta` and `EncloseAt` spawn git in process through `gitexec`, which reads the process-wide `PATH`.
   - `t.Setenv` panics in a parallel test or its subtests, so the card's verify fails.
   - Fix: keep the hostile-git test serial and drop the `t.Parallel()` claim.

2. **BLOCKING, card 12: the legs cannot share one repository in sequence.**
   - The card runs every leg in order as `t.Run` steps over one copy, "each over the commits the earlier legs left".
   - Today each shape row's create, rename and delete leg gets its own repository on purpose, and runs as a parallel subtest (`internal/planglyph/glyphchain_integration_test.go:89-130`: "each in its own repository", `newGlyphChainRepo` per leg).
   - The rename leg renames `row.glyph` and the delete leg then targets the same glyph. On one advancing repository the later leg's plan gate meets `glyph-not-found`, and the create leg's handle may already exist. The parallel sub-subtests would also race on the one work tree.
   - Fix: build the repository once, but run each leg from the base commit, for example each leg resetting to `base` before it starts, run serially. Or order the legs so that no two touch one symbol. State the choice on the card.

3. **BLOCKING, card 6: the two folded flows set environment variables, but the host flow is parallel.**
   - Both folded tests set process-global variables and say they run without `t.Parallel`:
     - `TestPRReviewGateFailureMail` sets `t.Setenv(agentname.StrandNameEnv, "")` (`internal/loomcli/prreview_mail_integration_test.go:72-75`).
     - `TestNoticeSeams_StampTheNoticesTheyPost` sets the same variable, plus `FABRIC_SKIP_GIT` and `FABRIC_SKIP_PUSH` (`notifystamp_integration_test.go:139-142,223-224`).
   - The host flow `TestWiring_SeamsReadConfigAndRecordsOverAPairHub` calls `t.Parallel()` (`wiringfamily_pairhub_test.go:81`), so `t.Setenv` in its steps panics.
   - Fix, either:
     - host the two steps in the serial pair-hub family, `TestRecordsFamily_BoardSkipSeamsStoreSeedAndFinishTheRecords` (`recordsfamily_serial_test.go:26-34`, serial, `BOARD_SKIP_GIT=1`), after checking the board-skip variable does not mask the notice and push steps; or
     - drop `t.Parallel()` from the wiring flow and say so.
   - The card's Edit target and the steps' signatures, which take the hub and location, change to match.

4. **LOW, card 16: the row verbs are misnamed.**
   - The card names `RenumberInsert` and `RenumberRemove` "as `planparser` exports them".
   - The exports are `InsertCard(ops RenumberIO, planDir, journalPath string, frozen []string, number int, slug, intent string)` and `RemoveCard(...)` (`internal/planparser/renumber.go:135,177`).
   - Fix: name `InsertCard` and `RemoveCard`.

5. **LOW, card 29: the seat-not-stopped row cannot come from a start error.**
   - The card drives every run-error class "through the real start error".
   - `seatengine.ErrSeatNotStopped` comes from a failing `Stop`, which `fakeShuttle` scripts through its existing `stopErr` and `stopErrGuid` fields (`internal/burlerengine/engine_test.go:165-167,214-215`), not through `halfScript.startErr`.
   - Fix: script that row with `stopErr`.

6. **LOW, card 28: one `TestConcludeHalf` row repeats another (test economy).**
   - `NotStarted` is defined in the facts as `ErrNotStarted` without `ErrSetupScreen`.
   - So the row "not started with a setup screen, which takes the generic wrap" builds the same facts as the "another run error" row: `NotStarted=false`, other classes false, `RunErr` set. It reaches the same branch.
   - The setup-screen classification is the caller's `errors.Is`, which card 29's flow row covers. Fix: drop the repeat row.

7. **LOW, card 15: `TestValidate_Findings` rows need a source root the rig does not give.**
   - `goodPlanVariant` returns only a plan directory. `Validate` also needs a source root, and the golden plan reads clean only once `materializeFiles` has written seven paths (`validate_test.go:92-126`).
   - The rows asserting `path-missing`, `verify-nested-module` (a nested `go.mod`) and `verify-package-missing` need per-row root contents. The card names neither the root nor the materialization, so each row's "exact count" depends on unstated setup.
   - Fix: state that each row validates against a `t.TempDir()` root filled by `materializeFiles` with the golden paths, plus the row's own files.

8. **LOW, card 31: the new export-for-test is avoidable.**
   - The card adds `export_test.go` with `KeepAssistReports` only so the assist rows can sit in the external `parentreview_test.go`.
   - `TestKeepAssistReports` and `TestKeepAssistReports_MissingLenses` already run in package `burlerengine`, and the assist rows share no setup with the parent-ask rows.
   - Fix: keep the assist moves as rows of one internal-package table in `assist_test.go`. That adds no export, which `PATTERN-test-only-code` and D5 prefer.

Tool calls:
- Read `delta_integration_test.go:72-137`, `glyphchain_integration_test.go:89-215` and the head of `repo_test.go`: the exploration had not shown how `PATH` is replaced or how the legs get their repositories.
- Read `notifystamp_integration_test.go` (41-60, 131-150), the `Setenv`/`Parallel` lines of the four pair-hub files, and `wiringfamily_pairhub_test.go:67-100`: the parallel and env state of the fold host was not in context.
- Grepped `planparser`'s exported renumber, rewrite, approve and amendment verbs, `recordsfamily_serial_test.go`'s serial status, the `Setenv` users and `fakeShuttle`'s `stopErr`: the export names and the stop-error seam were not in context.
