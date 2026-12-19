```yaml
lens: guard-reach
outcome: reported
```

guard-reach lens: for each guard, refusal or branch a card adds or relies on, I traced whether it can be reached.

**Per guard, reachable or not**

- **Card 1, window-target subtest.** The pair of `list-panes -s` with `sessionPaneWindowFormat`, then `list-windows` with `strandsMarkerFormat`, is reachable. The load adopts the unstamped `%9` binding (`adoptPaneGenerationLocked`, generation.go:121-136). The first `listStrandPanes` inside `ensureSelvagePaneLocked` (selvagepane.go:91) then enters `shellWindow` with a non-empty recorded id, so the pair fires before any Selvage rebuild. After the pair, the rebuild's `split-window` gets no scripted answer, so the add likely fails afterwards (see finding 3).
- **Card 1, family 4 sequence.** `display-message`, `list-sessions`, `display-message` is reachable. Under `answerGenerations`, the live probe runs, the stamps differ (`$0` against `$4`), the listing finds `svc-orig`, and the probe answers empty, which is a parse error (generation.go:121-136, 201-220; generation_test.go:137-155).
- **Card 2, `planShellEpisode`.** All four outcomes are reachable through the same switch it replaces (windoworder.go:240-264). The Windows input is reachable only on Windows.
- **Card 3, `shellWindowOf` in place of the loop.** Reachable; the decision is the same, since `recordedPaneIDs` returns only `SelvagePaneID` (selvagepane.go:225-240).
- **Card 4, the three stages.** All reachable:
  - the empty or own name (generation.go:202);
  - an errored `list-sessions`, which happens when no server answers (generation.go:206-208);
  - a probe error, which the unprobeable test already reaches (generation.go:211-214);
  - a namesake from another incarnation (generation.go:215-219).
- **Card 12, `source != dobbyengine.TemplateSource` before reading `chain.Places[source].Name`.** Reachable and needed. The template answers `-1` (tasksetting.go:307) with the inheriting value, so without the check the caller would index `-1` before `placementModeFrom` runs.
- **Card 12, `windowHubOf`.** Both branches are reachable: a resolve error, and an empty board (window.go `windowWorktree`).
- **Card 12, `titlePrimeName`'s error branch.** The state occurs, but the branch decides nothing (finding 2).
- **Card 13, `tentedRemoveFlagRefusal`.** Reachable. `remove` is not in `tentedRefusedVerbs`, so inside a tent the pre-run runs `wireTented`, which sets `c.tentedReed`; `--recursive` or `--detach` then reaches the rule (cli.go pre-run; tented.go:48-79, 96-109). The rule does not recur on another verb: no other brokered verb takes those flags.
- **Card 13, the method's kept nil check of `c.tentedReed`.** Reachable on every remove outside a tent.
- **Card 6, the `t.Skip` bodies in `realtmux_pty_other_test.go`.** Reachable off Linux by any subtest that calls the pty helpers without its own `runtime.GOOS` skip. It is a fail-safe on top of the per-subtest skips in cards 7–10; no finding.
- **Card 14, removing `deferHubRelease`'s two `os.Chdir` calls.** The state they guarded, a working directory inside the hub at the release probe, cannot occur after the change. The only directory changers, `t.Chdir` at smoke_resume_test.go:95,209 and smoke_lifecycle_windows_test.go:36, register after `deferHubRelease`, and cleanups run last-in first-out. No other test calls `os.Chdir`. The removal is safe; no finding.
- **Cards 11 and 19, step 6, first check: a deletion outside the first run's `Removable` set is restored.** Reachable only if step 2 was broken; it duplicates step 2; no finding.
- **Cards 11 and 19, step 6, second check: a test newly under "no coverage" means a deletion took a block's last holder.** Not reachable as described (finding 1).

**Findings**

1. **MEDIUM, design. Cards 11 and 19, Intent step 6: the second run's "no coverage" check cannot detect what it claims.**
   - A verdict's `reason`, which lists a test under "no coverage", is a property of that test's own run: a failed run, or one covering no block (cmd/testtiming/redundancy.go:33-35; runRedundancy at :273-275 lists failing tests there).
   - Deleting other tests never changes a kept test's own coverage. So a kept test cannot newly appear there because "a deletion took a block's last holder".
   - It appears only when a kept test now fails, for example over a deleted helper. A lost last holder leaves no trace in that list.
   - The proof that no deleted test was the only holder of a rule rests only on deleting from the first run's `Removable` set (redundancy.go:39-40). The step should say so, or compare the two runs' covered blocks.

2. **LOW, design. Card 12, `titlePrimeName`: its error branch duplicates a guarantee upstream.**
   - `fabricengine.PrimeName` returns `""` on every error path (internal/fabricengine/worktreelist.go:114 and :123).
   - So `titlePrimeName(primeName, primeErr)` returns `primeName` in every reachable state, and the branch it adds decides nothing.

3. **LOW, consistency. Card 1, window-target subtest: the card does not say whether `AddStrand` must succeed.**
   - The pair it pins is reached in the first `listStrandPanes` of `ensureSelvagePaneLocked` (selvagepane.go:91).
   - That function then rebuilds the missing `%9` Selvage pane through an unscripted `split-window`. The rule pinned by `TestEnsureSelvagePaneLocked_RebuildRejectsSilentSplitFailure` likely rejects that split (selvagepane.go:85-130), so `AddStrand` probably returns an error.
   - The card should state that the subtest asserts only the call pair and does not require the add to succeed.

**Tool calls**

1. `cmd/testtiming/redundancy.go:28-60` and testcover's `reason`: to see what "no coverage" means; the manifest held only the `removable` field.
2. `strand.go:617-700` and the `clearSelvagePaneBinding` call sites: the add path past the head the manifest showed, to check whether `%9` is cleared before the target choice.
3. `lifecycle.go:570-590`, `spawn.go:440-470`, `selvagepane.go:85-130`: the session pre-flight, the reconcile tail and the Selvage rebuild, to find the first `listStrandPanes` on the add path.

I created no throwaway repositories.
