```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, find what reads or describes it outside the diff's lines and report what the diff leaves wrong.

**Per change, the set found, covered or not**

1. **`RaddleWriteDeps.AutoApprove` replaced by `Mode`.** Covered.
   - Readers: `shedrecipe/entries_raddle.go`, `entries_raddle_test.go`, `shedrecipe/fixture_test.go`, `testkit/envkit/envkit.go` and `battencli/wire_seams_test.go` (`intentionallyNil`).
   - Wiring: `loomcli/raddlewiring.go` and `wiring.go`.
2. **New mode value `parent` in `_lym/raddle/state.json`.** Not covered for older binaries.
   - New-code readers are all switched to `AwaitsApproval` and covered: `loomshed/raddlefile.go`, `raddlewrite.go`, `loomcli/raddlewiring.go` (`StoreCold`) and `loomengine/raddletable.go`.
   - `battencli/dobbynotice.go:263` still tests for interactive mode only. The summary says that is deliberate, and `dobbyengine/doc.go:315` stays accurate.
   - A binary from before this change reads a recorded `parent` as "not interactive", that is as auto (finding 2).
3. **Waiting-notice line, note and refusal wording.**
   - Only `orch-role.md` reads the notice prefix; it is updated. No other test, parser or doc matches the old text (grep).
   - In parent mode the orch-role trigger does not hold under the autonomy module, and at `full` a cold answerer gets the ask first (finding 1).
4. **`raddle-approve` now also records the parent's approval.**
   - Covered: the verb help, `overview.md:1304`, the stencil's line 22.
   - Not covered: the `raddleverbs.go` file header (finding 3) and the `raddle-recipe.yaml` header (finding 4).
5. **Settlement-table row now reads `orch`.** Covered.
   - `stopclass_test.go`, the overview's rendered table, `ApplyAutonomy` and its test, `AutonomyForcedSetting`'s only caller `autonomySettingLookup` and its test.
   - `RaddleModeAt` asks `Decide`, so PATTERN-autonomy-table holds.
6. **`loom.raddle.auto_approve` not read under autonomy.** Covered.
   - `template.yaml`, `overview.md:1761-1762`.
   - The comment at `runprofile/template.yaml:3` is still true at off.
7. **New parent-mode prompt text.**
   - `raddle-template-agent.md` line 22 is updated. Its "in either mode" line, which now spans three modes, is left (finding 5).
8. **Raddle report doc.** `overview.md:972` still says "whether the operator changed the proposal", although the parent can now drive the changes (finding 6).
9. **Commit message.** It has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. No PATTERN changes are declared, so none had to land.

**Findings**

1. **MEDIUM, design.** `contracts/stencils/autonomy/autonomy-answerer.md` (and `contracts/orchrole/orch-role.md:238`).
   - Under halts or full, with the run's dobby module live, the raddle agent's `creel post --parent --expect-reply` goes to the autonomy module (`orchroute/runpost.go` `RunPostReceiver`). The module makes it a question item (`autonomyengine/mailbox.go:127-129`).
   - At full, the module starts a cold answerer before the orch sees anything (`mailbox.go:142`, `ActionAnswererStart` full=lym).
   - The answerer stencil has no rule that a raddle approval is never its to give. So the split can be approved by an answerer rather than the parent, against the entry's "files it only after the parent approves".
   - When the ask does reach the orch, it arrives as an `[autonomy] question` forward. Its instruction is "Answer a design question with the narrower reading" (`autonomy-question-narrow.md`), not the orch-role's raddle-approval rule, which triggers on "a line opening `raddle: ...`".
   - Evidence: `internal/autonomyengine/mailbox.go:127-145`, `internal/autonomyengine/item.go:71-72`, `contracts/stencils/autonomy/autonomy-answerer.md` ("When you answer" and "What you never do").
2. **MEDIUM, consistency (merge danger).** `_lym/landing/summary.md` `## Merge danger`.
   - The diff adds the value `parent` to the tracked raddle state record (`internal/loomshed/raddlestate.go:34`, under `_lym/raddle/`).
   - A binary from before the change tests `Mode == RaddleModeInteractive` in `verify`, `StoreCold` and `clearLastAttempt`. It would treat a parent-mode run as auto and file a proposal with no approval match.
   - So reverting is not clean, and the `two-way` door is wrong. The fix is `**Door:** one-way`.
   - Evidence: the removed lines of the diff at `internal/loomshed/raddlefile.go:235` and `internal/loomshed/raddlewrite.go:109,138`.
3. **LOW, consistency.** `internal/loomcli/raddleverbs.go:2`. The file header still says the second verb "records the operator's approval of it". It now records the parent's approval too.
4. **LOW, consistency.** `contracts/recipes/raddle-recipe.yaml:3`. The header says Raddle-Write "ends on the operator's approval of the proposal, or on the finished proposal when the run is in auto mode". Parent mode, which ends on the parent's approval, is missing.
5. **NIT, consistency.** `contracts/stencils/raddle/raddle-template-agent.md`, the line "Never call the … tool at any point in this session, in either mode". There are now three modes.
6. **NIT, consistency.** `docs/overview.md:972`. The raddle report "whether the operator changed the proposal": in parent mode it is the parent's requested changes that alter the proposal.

**Tool calls**
- grep for the old notice, note and help strings outside the changed files, and for test uses of `RaddleModeInteractive`. Context lacked any search of these readers.
- grep of `overview.md`, the raddle spec, the package docs and the `raddleverbs.go` header for approval wording. Context had not read those docs.

No throwaway repositories created.
