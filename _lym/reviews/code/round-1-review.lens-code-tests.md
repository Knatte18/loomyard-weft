```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens (critical behaviours and their pinning tests, plus narrow tests that a broad test could hold).

**Critical behaviours and the tests that pin them**

1. A click on the autonomy toggle writes the next `beam.autonomy` level to the clicked orch's own worktree. A wrong level or worktree puts an orch at full autonomy, so runs land without the operator.
   - **Step order (off→on→full→off):** pinned by `TestAutonomyToggle_StepsOffOnFullAndPrintsEachLevel` (`internal/beamcli/autonomytoggle_test.go:182`).
   - **The write:** none. Nothing covers `stepAutonomy` resolving the cwd's worktree and running the `lym config beam --set autonomy=<next>` child in `location.AnchorPath()`, nor the level the bar reads afterwards, at any tier.
2. The click line changes into `@lym_orch_dir`, the orch's worktree, rather than `@lym_button_dir`, a task's run directory, and runs `beam autonomy-step` with the socket, tmux and client. That line decides which worktree the write lands in.
   - None. Every sibling line (button, slack toggle, slack state, RC click) has a literal-string row in `TestComposeSwitchCommand` (`internal/reedengine/panebin_test.go:453-585`). `composeAutonomyClickCommand` and `composeAutonomyStateCommand` have neither a literal row nor an unresolvable-executable row there.
   - The only test that reaches them, `TestPinBindingsLocked_PinsTheToggleLinesOnlyWhenEverythingResolves`, computes its expected values by calling the compose functions themselves (`internal/reedengine/bindings_test.go:289-290`), so it checks nothing about the lines' content.
3. A click on the autonomy range runs the line pinned in `@lym_autonomy_click_command`, and the branch is bound only when that line is pinned.
   - Pinned by the `AutonomyOnly` and `All` rows of `TestBindingArgvs_…` (`internal/reedengine/bindings_test.go:221-239`).
   - Also pinned by `TestPinBindingsLocked_…` checking that the branch is bound (`bindings_test.go:307`).
4. The toggle is shown only for an autonomy word, is red at full and is placed after away.
   - Pinned by `TestStatusFormatActions_TogglesFollowTheFollowButton`, `Autonomy` row (`internal/reedengine/bar_test.go:601-606`).
   - Display only, so not critical.
5. The two new options are unset when they cannot be composed.
   - Pinned by `TestPinGeometryOptionsLocked` (`internal/reedengine/windowsize_test.go:75-76`, `105-106`).
6. Production keeps a 100 ms boot poll and a 50 ms socket poll (`NewOver`, `lock.go:139-140`).
   - None, but not critical: a wrong value costs time, not data.

**Findings**

- **MEDIUM · design** — `internal/beamcli/autonomytoggle.go:138` (`stepAutonomy`)
  - No test drives the toggle's write. Nothing would fail if the `lym config beam --set` child ran in the wrong directory, set the wrong key or value, or the read and the write disagreed on the worktree.
  - A wrong write sets an orch to full autonomy, so runs land without the operator.
  - Evidence: `autonomytoggle_test.go:182-207` tests only `nextAutonomy` and `autonomyToggleWord`. A grep of `internal/**/_test.go` finds no reference to `stepAutonomy`, `worktreeAutonomy` or `autonomy-step`.
  - Fix: one broad test of `beam autonomy-step` over a `hubforge` hub (tier 1). Run it in a beam's anchor and assert that `hubgeom.Autonomy` reads the next level and the prime's level is unchanged.
- **MEDIUM · consistency** — `internal/reedengine/panebin.go:577` and `601` (`composeAutonomyClickCommand`, `composeAutonomyStateCommand`)
  - The autonomy click and state lines have no literal row in `TestComposeSwitchCommand`'s table, though every sibling toggle line has one.
  - A click line that changed into `#{@lym_button_dir}` would write a task worktree's `beam.autonomy`. So would one that dropped the `##` doubling or named the wrong verb. All of these pass every test.
  - `TestPinBindingsLocked` derives its expected lines by calling the same compose functions, so it is tautological for their content.
  - Evidence: `panebin_test.go:481-585` holds no autonomy rows; `bindings_test.go:289-290`.
  - Fix: add posix and pwsh rows for both lines, and two unresolvable-executable rows ("pinning no autonomy click", "pinning no autonomy state line"), to the existing tables.

No narrow test the diff adds was found that an existing broad test already holds. The new tier-0 tables extend existing tests or replace removed tier-2 rows one-for-one.

Tool calls:
1. Grepped the test files for references to the autonomy compose functions, verbs and step helpers, to find any test of the step and the lines. The manifest held no search of the test files.
2. Grepped `panebin_test.go` for its test functions and sibling compose rows, to find where sibling lines are pinned. That file was not in the manifest.
3. Read `panebin_test.go:440-599` to confirm the sibling rows are literal strings and that no autonomy row exists. That file was not in the manifest.

I created no throwaway repositories.
