---
verdict: BLOCKING
findings:
  - id: F26
    severity: BLOCKING
    class: scope
    location: _lym/plan/02-workspace-builder-seam.md:125
    summary: "With no fabric test installing a builder, TestCloneOneURL_JoinsTheNamespacedHub's IgnoredFilesBesideTheOnesLymWrites row fails: it wants `.vscode/launch.json, secret.env` (clone_singlerepo_integration_test.go:383), but git's `.vscode/` entry is expanded only when a written path sits under it, so the refusal names `.vscode/, secret.env`; card 2 does not edit the test (broken site: the leaveLymsIgnoredFiles paragraph, line 102)"
    fix: "In card 2, add `internal/fabricengine_test#TestCloneOneURL_JoinsTheNamespacedHub` under **Edit:** (checked with `lym loom validate-plan --overlay`, which reports no blocking finding). In the leaveLymsIgnoredFiles paragraph (line 102), say the IgnoredFilesBesideTheOnesLymWrites row now wants `ignored files in <prime>: .vscode/, secret.env`, since with no builder `ignoredWork` keeps the wholly ignored directory as one entry. Move the row's assertion that a foreign file beside lym's editor files is named alone to TestCloneReset_CountsTheEditorFilesAsLyms: with `&Workspace` installed and before the passing clone, add `.vscode/launch.json`, assert the --reset clone refuses naming `.vscode/launch.json` and neither editor file, then remove it and run the passing clone. Unverified: that the edited row and the moved assertion pass, and that each fails once the code it covers is broken; no test was run."
  - id: F27
    severity: BLOCKING
    class: design
    location: _lym/plan/03-fabric-test-imports.md:90
    summary: "Cards 3 and 2 leave facts to be found out while they run: card 3 does not know which heddle state fails Seam.Made and Seam.TookIn, and if it finds none it drops the failing-seam halves of the moved subtests, against D5 and D12, which keep a moved test's assertions; card 2 (lines 171, 177, 189, 191) leaves four more such facts open"
    fix: "In card 3, replace the Unverified sentences and the fallback sentence (`If no heddle state fails the seam...`, lines 90-94) with the state to use. `Renderer.Render` returns an error when it cannot read a file target's path (`internal/heddleengine/render.go:135-137`), before it looks at the exclude list, and both `Seam.Made` and `Seam.TookIn` return it. For the clone subtests, the code origin commits a file under `CLAUDE.local.md/`, so the cloned prime holds a directory there. For the pull subtest, make a directory at the prime's `CLAUDE.local.md`, removing a rendered file there first, and commit a change to `AGENTS.md` on the code origin in place of `moved.txt`. Unverified: that the clone and its wiring get past the tracked directory, and that each moved assertion fails once its code is broken; nothing was run. In card 2, replace each open fact with what the code shows. Line 171: no settings state fails Build after Check passed, since both read the same prime file, `vscode.WorkspaceSettings` returns settings that are no JSON object unchanged (`internal/vscode/workspace.go:89-92`) and `vscode.BuildWorkspace` refuses only members named folders or settings (lines 38-40), so the two build wraps have no test. Line 177: pushRecordsStore is `git push origin` in `h.PrimeRecords()`, which an ideengine test runs through gitkit. Line 189: the absent beam file cannot fail that way, since `hubWorkspaceFolders` lists a pair with an unreadable record as no beam (`hubworkspace.go:442-448`); the check's CodeLauncher assertion is what holds. Line 191: `seed` writes the worktree config before it regenerates (`internal/ideengine/spawn.go`), so the planted directory fails the spawn there; unverified, since `vscode.WriteConfig` was not read."
prior:
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
    answer: "Settled by the added entry 'Added after Discussion (parent, 2026-11-30): Workspace file assertions live in ideengine tests', which card 2 and the overview carry."
  - id: F25
    status: resolved
    answer: "AnchorChangeListsThePairAtItsNewAnchor reads the file the anchor change wrote under the real builder."
---

Round 3, incremental.
The prior findings are resolved.
Both new findings rest on reading the code; no test was run.

### [BLOCKING] A clone test fails once no fabric test installs a builder

**Location:** `_lym/plan/02-workspace-builder-seam.md:125`
**Issue:** `ignoredWork` replaces a wholly ignored directory with its files only when a written path sits under it,
and `lymWrittenInPrime` will take the editor paths from the builder, which fabric's test binary lacks.
Card 2's own `TestCloneReset_CountsTheEditorFilesAsLyms` paragraph states the same behaviour.
The failing sentence at line 102 predates the round-2 fix.
The finding is placed on the changed line that bars installing a builder, and focus entry 5 asked for the verdict.

### [BLOCKING] Facts the plan leaves to the implementer, one of which decides whether assertions survive

**Location:** `_lym/plan/03-fabric-test-imports.md:90`
**Issue:** The rubric makes a research step a finding.
Card 3's fallback would delete the only assertions that a failing seam reaches a clone's result and error, the verb's output and a pull's result, log and line.
The code answers the question, so no fallback is needed.

## Rejected

Focus entries judged as no further defect:

- Entry 1: a read's kept error, the failed origin-record read's rollback and regeneration, and a non-nil teardown cause are all stated.
- Entry 2: card 2 names its search, and every check the search hits installs the builder.
- Entry 3: card 2 prescribes no test builder, and the moved anchor-change assertion fails without `wireAtTarget`'s regeneration, by reading.
- Entry 4: card 3 adds no stand-in; the provocation question is F27.

Seen and not raised, since an incremental round takes a new finding only at BLOCKING on changed text.
Several are real defects:

- Card 8 does not say that an anchor move clears the run-records flag, as `add.go:693` does, so its rule would commit an absent root.
- Card 10: `ResolveShortname`, `AdoptRecordedAnchor` and `SubpathBeforeReset` return `*Refusal` for texts with no way forward to split off, against the overview's "Stops that name no way forward".
- Card 9: `CheckoutVerdict` returns no refusal, so `*ErrMergeInProgress` and the anchor stops have no stated way to the caller. Card 8's move-record stop, kept as text, would lose its `*AnchorStopError`.
- Card 11: `FieldCloneHub` reads completeness, work and the reset target together, starting git processes today's code does not (D2).
- Card 11: no sentence says `CloneHub` returns what `teardownHub` returned, which carries the residual hub path, and no field runs `resolveEffectiveWarpURL` for a one-repository hub.
- Card 7 reads the records worktree list even when a code entry already holds the branch, and card 8's `FieldAddHead` can read the default branch past a detached HEAD (D2).
- Card 5: `seedLymJunction` re-points a link whose `PointsTo` fails, where the card says that error is returned.
- Card 8's rollback "recorded its effect" and the overview's "every action that ran" give a partly failed action opposite answers.
- Card 2: `HubWorkspaceFilesForTest` takes no lock wait, so `ListsFolderAddedWhileWaitingForTheLock` now depends on the production wait.
- Card 2: the unreadable-beam-settings fallback has no `TestBuildWorkspaceFile` row, and no search is named for the mutation lists and tests outside fabric.
- Card 9's "Unverified" at line 71 sits on unchanged text.
