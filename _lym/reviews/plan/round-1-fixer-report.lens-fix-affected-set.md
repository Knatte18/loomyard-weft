Task: fix-affected-set lens. I reran each set-based finding's search and checked whether the fix covers every member.

Findings I left unchecked: F9 (the fixer already reran its grep without the filter), F10, F13, F14, F15, F16 and F19. F2, F3, F7, F11, F12, F17 and F18 are not set-based. Of the set-based ones I reran F1, F4, F5, F6 and F20.

**MEDIUM — card 2, Tests in fabric (the F5 rewrite and the list of `TestRegenerateHubWorkspace` subtests it removes).** One more subtest of `TestRegenerateHubWorkspace` relies on fabric reading the prime's settings, and card 2 neither rewrites nor removes it.
- `internal/fabricengine/hubworkspace_integration_test.go:680-688` writes `{"editor.tabSize": 2}` to the prime's `.vscode/settings.json` and fails with "a changed prime settings.json recorded no file_written" unless a regeneration records a write.
- Under the echo builder, `WorkspaceFile` carries no settings, so the bytes stay the same, nothing is written, and that assertion fails.
- This subtest is not among the six that card 2 says move to the IDE module (`WarnsAboutRelativeSettingKeys` at :340, `SplicesTheBeams…` at :491, `FailsOnUnreadablePrime…` at :733, and the rest). It is also not the F5 subtest.
- The same F5 set has this member: tests whose assertion needs fabric to read prime settings. The fix covered only `FailedRegenerationWarnsAndLeavesTheVerbResultAlone`.
- Card 2 should either drop the settings step from this subtest, keeping its other write-and-no-write steps, or move the settings-change rewrite to `TestBuildWorkspaceFile` and the spawn scenario's "a second regeneration records no write" check.

Sets that came back complete:
- **F1:** card 8, card 9 and card 11 each drop `keepingLastError` from their Uses lists. The code still has other users (`merge.go`, `handover.go` and more), so the helper stays.
- **F4:** the other ideengine checks that touch the workspace path need no builder:
  - `checkTaskSlugOpensBareFolder` (:283/:346) and `checkBeamWithoutReadableOriginOpensBareFolder` (:497) compare existence before and after, or assert absence.
  - `resetPrimeEditorState` (:124) only removes the file.
  - Outside fabric, `internal/machinecli/start_test.go:214` only computes the path. I did not read whether it also reads the file.
  - `internal/boardengine/originreconcile_integration_test.go` is `TestReconcileOrigin_EndedRuns`, which card 2 already names.
- **F6:** `readWorkspaceFolders` is also called at `hubworkspace_integration_test.go:129` and `:547`. Both still read the written file, which matches the fix.
- **F20:** `pattern/PATTERN-shed-driver.md:146` is the only PATTERN line naming `shedrun.RunsRootRel` for Add, and card 8 now lists it.

Calls made:
1. Grepped ideengine test checks for workspace path use, for the F4 set; my context had only the spawn checks the review cited.
2. Grepped test files outside fabric that read the workspace file, and fabricengine test lines that touch settings.json, for the F4 and F5 sets; my context lacked both lists.
3. Grepped `keepingLastError` users, `RunsRootRel` in `pattern/` and `docs/`, and `readWorkspaceFolders` callers, for the F1, F20 and F6 sets; my context lacked them.
4. Read `hubworkspace_integration_test.go:660-692`, the machinecli test's workspace references and `spawn_hub:118-128`, to classify the set members the earlier calls found.
