```yaml
lens: code-correctness
outcome: reported
```

I applied the code-correctness lens: I ran each function and branch the diff adds or changes on a concrete input.

**Functions and branches, the case I ran, and the result**

- **`runFlow` (`internal/heddlecli/cli_integration_test.go:85`):**
  - With no steps, the loop does nothing. Correct.
  - When a step calls `Errorf`, `t.Failed()` is true and the flow stops with `Fatalf` naming the step. Correct.
  - When a step calls `Fatalf`, for example inside `requireRefusal`, the goroutine exits before line 90 runs. The flow does stop, but the step's name is never printed (finding 2).
- **`removeAgentFiles`:**
  - Files absent: `ErrNotExist` is skipped. Correct.
  - Files present: they are removed. Correct.
  - Any other error: `Fatalf`. Correct.
- **`seedStore(nil)`:** it saves an empty store that replaces the earlier one, as its doc comment now says. Correct.
- **`HubResolutionRefusals`, the Bolt rename:**
  - On success, the checkout is renamed back explicitly; the cleanup's later `os.Rename` fails silently because the `.moved` path is gone. Correct.
  - If `requireRefusal` calls `Fatalf` in between, the checkout stays moved until the flow ends. No later step runs, so nothing is left inconsistent. Correct.
- **`RenderRefusesWhileTheBoltLockIsHeld`:**
  - The explicit `Release` runs, then the cleanup releases again with its error ignored (lines 421 and 429). Harmless.
  - If a `Fatalf` fires before line 429, the lock is held until the flow ends, and the flow has stopped. Correct.
- **Preconditions in flow 1:**
  - `RefusalsSaveAndSyncNothing` still sees `heddle.json` absent.
  - `WriteHoldsTheBoltLockAndCommitsNothing` still sees a clean Bolt checkout and no `CLAUDE.local.md` in the prime.
  - `ShowWritesNothing` and `RenderRefusesWhileTheBoltLockIsHeld` see no rendered file, thanks to `removeAgentFiles`.
  - `ChangeStoreReturnsErrorsAndWarning` reseeds an empty store first, so its `Get("rules")` check is live.
  - All correct.
- **`SyncFailureKeepsTheSave`:** it now runs with the unmarked prime `CLAUDE.local.md` left by `RenderWarnsOfAnUnmarkedFile`. The render failure lands in `failed`, while the sync warning is in `warning` and the store check is separate. Still correct.
- **Flow 2 preconditions:**
  - `OverrideVerbs` sees no override setting and no override file, since no earlier step wrote either.
  - `MalformedOverrideFileIsWarnedOfAndListStillWorks` reseeds the store.
  - The conditional-entry step switches the setting off and removes the override file, which exists by then.
  - `ImportPatternMovesTheCommittedEntries` sees no `PATTERN.md` and expects no warnings, and no warning source is left.
  - All correct.
- **`RenderWritesFileTargetsAtTheAnchor`:** worktree-root files are removed first, so the "no file at the worktree root" check is live. The render from `pairAnchorDir` resolves the pair at `backend`. Correct.
- **`WriteRendersEveryLiveWorktree`:** fresh content ("first rule") is checked at the pair's anchor, and the `../out` anchor record replaces the one `ReanchorPair` wrote. Correct.
- **`RenderChoosesAnExistingWorktree`:**
  - The pair directory is already gone from the previous step, so `render <pair>` still hits the prune refusal.
  - Comparing the whole exclude file still fails if the refused renders seed the prime's lines.
  - Correct.
- **`RenderSeedsAndWritesThePrime`:** the exclude assertion can no longer fail (finding 1). The marker assertion on the agent files is live, because the previous step removed them.

**Findings**

1. **BLOCKING, design.** `internal/heddlecli/cli_integration_test.go:928`, `RenderSeedsAndWritesThePrime`. The check that the prime's exclude lines were seeded passes even if render seeds nothing.
   - Evidence: `ReanchorPair` (line 770) calls `WireJunctionsWith`, which seeds `fabriccore.WarpExcludeLines("backend", …)` (`internal/fabricengine/junction.go:117`, `internal/fabriccore/excludelines.go:119-126`). That writes `/backend/CLAUDE.local.md\n`, `/backend/AGENTS.override.md\n` and `/backend/.heddle\n`, each newline-terminated by `WithExcludeLines` (`excludelines.go:84`).
   - `stripExcludeLines` drops only lines that equal `/<name>`, so those lines stay.
   - The test's `strings.Contains(exclude, "/"+excluded+"\n")` matches each of them as a substring.
   - Result: the deleted subtest's rule, that render seeds the prime's exclude lines, is no longer checked.
   - Fix: match whole lines, for example by splitting the file into lines and requiring a line equal to `"/"+excluded`.
2. **LOW, design.** `internal/heddlecli/cli_integration_test.go:85-90`, `runFlow`. When a step stops with `Fatalf`, the step's name is never reported, so the failure can only be traced by file and line.
   - Cause: `Fatalf` calls `runtime.Goexit`, so the step-naming `Fatalf` at line 90 never runs. Many steps stop this way, through `requireOK` and `requireRefusal`.
   - The pilot's runner (`internal/ideengine/spawn_scenario_integration_test.go:20-31`) runs each step as a subtest, which names it in every case.

**Tool calls**

- One grep of the line numbers of the cited test lines and of `seedWarpExcludeLines` in `junction.go`: my context held the diff hunks but not their current line numbers. No throwaway repository was created.
