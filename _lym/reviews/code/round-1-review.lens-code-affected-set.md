```yaml
lens: code-affected-set
outcome: reported
```

Task: `code-affected-set`, meaning everything the diff's changes force outside the lines it touches.

## Affected sets

1. **`dropForkedAccounts` renamed to `writeNewBeamSettings`**
   - Its only caller is the `MarkBeam` closure at `internal/loomcli/pawlwiring.go:104`, which is updated. No reference to the old name is left.
   - Covered.

2. **`fabricengine.AnchoredPathHasContent` loses one caller**
   - It still has callers in `internal/loomcli/landingdeps.go:603`, `internal/loomcli/sharedbootstrap.go:202` and `internal/weavercli/wiring.go:111`, so no dead code remains.
   - Covered.

3. **`BeamYamlWithoutForkedAccountsSubject` renamed to `NewBeamSettingsSubject`, with a new commit subject**
   - The caller and the row in `internal/loomcore/runnotices_test.go:51` are updated. No other reader or text holds the old subject.
   - Covered.

4. **`MarkBeam` seam contract**
   - Production filling: `pawlwiring.go`.
   - Contract docs: `internal/pawlengine/deps.go` and `internal/pawlengine/doc.go`, both updated.
   - Fakes in `pawlengine/world_test.go`, `shedrecipe/fixture_test.go` and `envkit.go` are no-ops that this change does not affect.
   - `pawl-recipe.yaml` and `shedrecipe/entries_pawl.go` describe Beam-Up without its config writes, so nothing there is stale.
   - Covered.

5. **A new beam now holds `pull_request: off` in its own file**
   - **Who marks a beam:** no production call found passes a beam mark when it creates a pair, so a new beam still reaches the unmarked branch and gets the write.
   - **Readers through the one lookup:** the landing seam (`internal/loomcli/landingdeps.go`), `PullRequestMode` for `ready` and `reviewWait`, and the board display (`internal/hubgeom/beammodes.go`). All take the nearest place, so they need no change.
   - **Tests that read the setting:** `internal/beamcli/deps_integration_test.go:113-130`, `internal/hubgeom/beammodes_integration_test.go` and `internal/loomcli/readsfamily_landing_test.go`. The first two write their own files; the last writes its own config layer. None of the hits runs Beam-Up first.
   - **Task pairs forked from the beam:** they now inherit `off` in their own `beam.yaml`. Not covered in the text, see finding 1.

6. **The config-change notice leaves out `beam.pull_request` on a beam's landing**
   - The comment on `configChangeNotice` and both `finalize_test.go` rows are updated.
   - The row on keys neither side holds still tests that rule through `window_placement` and `shuttle`.
   - My search found no other doc, stencil or PATTERN text that lists the unnamed keys.
   - Covered.

7. **Text that describes a new beam**
   - Updated: `lym beam create` help, `internal/beamcli/doc.go`, README, `docs/overview.md:1028`, `contracts/orchrole/role-beams.md`.
   - Checked and not stale: README's beam paragraph under "Beyond the run", `internal/heddleengine/glossary.md:54`, `docs/getting-started.md`, `role-pull-request.md`, `role-landing-halts.md`, and the ready and land help.
   - Covered.

8. **Rule documents**
   - `pattern/PATTERN-config-layers.md` (per-task lookup) and `pattern/PATTERN-landing.md` (pull request mode) still describe the code correctly. Neither mentions the account drop, so neither needs the new write.
   - The directive declares no PATTERN changes.
   - Covered.

9. **Commit message and trailers**
   - The message matches the diff. The board entry is labelled `enhancement`, so I raise no missing `Root-Cause:` trailer. No departure or loosened check needs a trailer.
   - Covered.

## Findings

**1. LOW, `consistency`, `contracts/orchrole/role-beams.md:22` (same gap at `README.md:104`)**
- **Summary:** the text gives `lym config beam --set pull_request=<value>` in the beam's worktree as the way to change the start value. It does not say that a task whose worktree already exists keeps `off`.
- **Why the diff causes it:**
  - A task's records fork from the beam's, so its `beam.yaml` now holds the beam's `off`.
  - The lookup reads the task's own worktree file before the beam's.
  - Before the diff, a beam that set no value left its running tasks following the chain live.
  - Now an operator who turns on `review` mid-project still gets landings with no review from every task already forked, and nothing tells them.
- **Evidence:**
  - `pattern/PATTERN-config-layers.md:147-150`: a task reads its own worktree file first, which is forked from its parent.
  - `internal/dobbyengine/tasksetting.go`, `lookupWithPlace` and `readsOwnFiles`: only `beam.window_placement` is exempt from that read, besides the account keys, which have their own walk.
- **Fix:** add one clause to `role-beams.md` saying the new value reaches tasks started after it, and that a task already running needs it set in its own worktree.

## Tool calls

1. Grep for the config-change notice and `beam.task_account` in docs, contracts, pattern and code: my context held only the function itself, not other text describing it.
2. Grep for text and tests on making a beam: my context held only the files the diff changed.
3. Grep for tests touching the pawl rows and the pull request setting: my context held only the two changed tests.
4. Grep for callers that set the beam mark when creating a pair, and for pull request wording in the other docs: my context showed `addOriginRecord` but not who passes the mark.
5. Read of `pawlwiring_test.go`, other Beam-Up descriptions, and the `ReadyReads` test: none were in my context.

I created no throwaway repository.
