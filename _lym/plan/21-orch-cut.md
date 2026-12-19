# Card 21 — orch-cut

**Edit:**
- `internal/orchengine#`

**After:**
- `17-orch-rig`
- `18-orch-trigger-table`
- `19-orch-cycle-flow`
- `20-orch-restart-flow`

**Intent:**
Cut `internal/orchengine`'s narrow tests from the redundancy report, one card for the package; the package only folds (D1), so no production file changes.

1. Work from the before-cut report card 17 took at `.scratch/test-redundancy-test-cut-cli-misc.md`, before any test of the package was deleted; its stderr line and the package's candidate list are the evidence, and the file is not committed.
   When card 17's command failed or was refused, the card deletes by D5's criteria alone.
2. Delete a listed candidate when D5's Deleted criteria hold: `TestWatcher_Triggers`, `TestWatcher_CycleFlow`, `TestWatcher_RestartFlow` or a kept table asserts the same outcome over a case that reaches the same branch;
   or it pins static wording, such as `prompt_test.go`'s `TestHubRole_ListsEverySideFileWithItsEvent` and the wording half of `TestRenderPointers_MultiLineOverrideFails`;
   or it exists for one past finding with no kept break.
   A value Go fills or a fragment Go chooses (the paths, reset time and stop verb `TestRenderPointers_OneLineNamingTheirPaths` asserts, the presence line, the active role files) stays as a row of a kept test.
   Otherwise the case becomes a row of the kept test of its rule; groups that fold into one table each are the compaction timeouts, the two defer turn ends, the soft defers, and the hook-delivered pointer pair.
   A `//testtiming:keep` test (`prompt_test.go`'s three, `state_test.go`'s three, `TestWatcher_HookDeliveredPointerIsSkippedAndAnythingElseIsTyped`, `TestWatcher_RefusedResumeStartsTheOrchFresh`) folds only where the target's one keep reason can name what each folded test pins; otherwise it stays apart under its name (D5).
   The keep reason at `internal/orchengine/prompt_test.go:213`, on `TestRenderPointers_OneLineNamingTheirPaths`, names `TestRenderPointers_MultiLineOverrideFails` as its covering test; once that test's wording half goes, the reason is rewritten to name what covers the render paths then.
3. Keep `TestSeamInvariants_AllowlistOnly` in `seam_enforcement_test.go` (D5), the watch-loop tests of `watchloop_test.go` for the loop's error cap and binary check (D2), and `TestWatchDobby`.
4. Replace each call of the wrappers card 17 left (`newCompactEnv`, `newSoftEnv`, `newRestartEnv`, `limitedWatchEnv`, `restartEnv`) with `newWatchEnv(t)` and its option, then delete the wrappers, and every helper nothing reads after the cut (D5).
   No test file outside `watcher_test.go` and `fakecreel_test.go` then declares a rig helper (D3).
5. The change description's `internal/orchengine` list names, per deleted test, those card 18 deleted included, the row or flow holding its rule, or names it as a wording pin or a past finding with no kept break.

No comment, `doc.go`, `pattern/*.md` background or guard allowlist names an `internal/orchengine` test file or helper (D8), so no text edit is expected; a comment inside the package's tests that names a deleted test is updated.
The package ends with fewer test lines and fewer top-level tests than its before figures in the overview, counting the three tests cards 18 to 20 add.

**ImpactSummary:** Test-only across `internal/orchengine`'s `_test.go` files; production code and the seam enforcement test are untouched.
