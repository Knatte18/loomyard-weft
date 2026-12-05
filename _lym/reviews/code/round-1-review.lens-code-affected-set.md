```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set, finding what the diff's changes force outside the lines it touches.

**What each change reaches, and whether the diff covers it**

1. **`checkOrchAccount` replaces the inline `renewOrchAccount` call in `startOrch`.** It reaches `BeamUp` (through `lym beam start` and `--all`) and `BeamUpWorktree` (from loomcli and battencli), since both run `startOrch`.
   - `orchcli/doc.go:48-49`: covered.
   - `startOrch`'s doc comment (start.go:661): covered.
   - `beam start` Long help (beamcli/cli.go:348-349): covered.
   - spawn.go header: covered.
   - `docs/reference/claude-accounts.md:246-251` "The orch's account": not covered. It still says a failed check relaunches the orch, with no word on the in-pane handoff. That is finding 1.
2. **`move-account` gains `--on-failed-check`, and `moveAccount(always bool)` takes a new parameter.**
   - Callers `moveAccountCmd` and `TestMoveAccount`: updated.
   - `moveaccount_integration_test.go:71` runs the command with no flag, which means always, so it is unchanged and still right.
   - The `move-account` Long text: covered.
   - doc.go:56-59 describes the `StartAccountMove` path ("whenever the orch's setting resolves to another account"). `StartAccountMove` still passes false, so the text is still accurate.
3. **`StartAccountMove` is split into an exported wrapper and an unexported `startAccountMove`.**
   - Caller `claudecli/placeaccount.go:57` keeps its signature, and the doc at `claudecli/doc.go:15` is still accurate.
   - The exported doc comment no longer says that the child's output goes to the watch log, or that the call is a no-op under `go test`. Those two facts now appear only on the unexported function. That is finding 2.
4. **The error and log text changes ("move to its new account" becomes "move to its account", plus an `onFailedCheck` log field).** No test, doc or logging inventory quotes the old text, so nothing outside the diff needs to change.
5. **New `orchCLI` seams `callerInPane` (wired to `proc.IsAncestor`) and `startAccountCheck`.**
   - Production wiring in `wireCLI` is present, so `PATTERN-test-only-code` is met.
   - `internal/proc/doc.go:28` says `IsAncestor` is always false on Windows. The diff's docs (doc.go:48, beamcli help) present the handoff as unconditional and say nothing of that platform limit. The correctness of that behaviour belongs to the other lenses. The doc side of it is folded into finding 1, and I raise no separate finding.
6. **Rule documents.**
   - `PATTERN-config-key-names`: the new help, warning and Long text name no config key beyond the existing `beam.account`, so it is met.
   - `PATTERN-refusal-way-forward`: the warning for a failed start names a way forward.
   - `PATTERN-child-processes`: the change reuses `startDetached`, so nothing new is introduced.
   - No declared PATTERN changes, and no stencil is touched.
   - The root `CLAUDE.md` does not exist; only `CLAUDE.local.md` is present, and it states no docs rule.
7. **Commit messages.** 9a050800b carries a `Root-Cause:` trailer that names the defect the diff removes: the removal ran inside the strand's own pane process tree. There is no `Pattern-Departure:` or `Loosened-Check:` trailer. The test change that turns `want` into `nil` for the in-pane rows applies only to the new rows, so no existing check was loosened.

**Findings**

1. **LOW**, class `consistency`, `docs/reference/claude-accounts.md:246-251`.
   The operator reference for "The orch's account" was not updated. It still says a bring-up's failed check relaunches the orch inline. It does not say that `lym beam start` run from the orch's own pane hands the check and relaunch to a detached process, reports a warning instead, and records the outcome in the orch's watch log. The `lym claude account set` paragraph at lines 261-263 of the same doc does describe the detached relaunch, so the two sections now disagree.
   Evidence: `docs/reference/claude-accounts.md:251` against the new behaviour at `internal/orchcli/moveaccount.go:176-186` and `internal/beamcli/cli.go:348-349`.
2. **NIT**, class `consistency`, `internal/orchcli/moveaccount.go:41-44`.
   The exported `StartAccountMove` doc comment lost two facts that matter to its outside caller (claudecli): the child's output is appended to the orch's watch log, and the call is a no-op under `go test`. Both moved to the unexported `startAccountMove` (moveaccount.go:50,53). A reader of the exported symbol can no longer judge it fully, which falls short of "necessary and sufficient".
   Evidence: diff 002 lines 185-190 against moveaccount.go:41-53.

**Tool calls**
- Grepped the repo for `move-account`, `StartAccountMove`, the old error text, `moveAccount(` and "own pane": to find callers, docs and fixtures beyond the manifest.
- Grepped docs and module doc.go files for account and relaunch wording, read moveaccount_integration_test.go:40-80, and grepped for existing caller-pane helpers: to find docs describing the changed behaviour and the integration test's `move-account` call.
- Grepped claude-accounts.md and overview.md for beam start and relaunch lines: to locate the operator doc's account section.
- Read docs/reference/claude-accounts.md:240-274: to check its wording against the new behaviour.
- Grepped the docs for the changed log message: to check whether the logging inventory quotes it.

No throwaway repositories were created.
