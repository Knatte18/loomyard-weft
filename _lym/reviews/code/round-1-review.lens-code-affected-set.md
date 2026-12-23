```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set, covering what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. **`ParentUnmerged` and `judgeParentMerged` now ask for a merge-in only when it would change the beam**
   - Covered: the `ready` help, the `ready` section of `beamcli/doc.go`, the `landDeps` comment on `ParentUnmerged`, `parentTipFacts`, the integration flow, and the `TestMarkReady` row.
   - `ParentConflicts` and its callers (`pr.go:222`, `mergeparent.go:61`) are unaffected.
   - The refusal texts at `land.go:426` and `land.go:428` still hold.
   - Not covered: the `merge-parent` help and doc section (finding 2).

2. **`landMergedBeam` and `upstreamEqualsBeam` land with no merge-in, no gate and no resolver**
   - Covered: the `Finalize.Call` tail, `landingshed/doc.go`, `docs/overview.md`, the Parent lock bullet in `PATTERN-landing.md`, and the `TestFinalize_PullRequest` rows.
   - Not covered: the resolver rule in `PATTERN-landing.md` (finding 1), and the wording around `parentPushBlocks` (finding 3).
   - `mergedButNotPulledReason` still names "the parent-side merge" (finding 4).
   - `FinalizePastMerge`, the cancel path and the teardown readers of `ParentHoldsTaskWork` ask a content question that still answers correctly.

3. **The dobby flags and lands an unflagged beam whose pull request is merged**
   - Covered: `dobbyengine/doc.go`, `land.go`, `loop.go`, `role-beams.md:59-60`, `docs/overview.md`, both pattern files, and the `ready` help.
   - The review-wait notice still says "flagged ready". That is correct, since a merged pull request never awaits review.
   - `holdReadyBeam` and its notices, the import allowlist in `ghguard_test.go`, `loomcore/landrecheck.go`, `role-pull-request.md` and `stopclass` are unaffected.
   - Not covered: `pr open` on a merged pull request (finding 5), the move procedure in `role-beams.md` (finding 6), and the `landDeps` caller note (finding 7).

4. **`beamLandReading` moved to `dobbybeamland.go`**: its only caller is `hubLandSeams`, and the ratchet entry is lowered. Covered.

5. **`landWorld.MarkReady` now sets `ready`**: the change is local to the test fake. Covered.

6. **Stencils, specs, config templates and declared PATTERN changes**
   - No stencil or spec describes the changed behaviour, and none was changed.
   - `dobbyengine/template.yaml:7` describes `trail` as "always" using a pull request (see finding 1).
   - My directive declares no PATTERN changes, and no commit carries a `Pattern-Departure:` trailer.

**Findings**

1. **MEDIUM, design**, `pattern/PATTERN-landing.md`, `## Pull request mode`
   - Summary: the rule there is left contradicting the new landing. It says only landingshed's one resolver decides whether a landing uses a pull request, from `beam.pull_request`, GitHub's rules and the rest.
   - `landMergedBeam` decides "no pull request" for a beam with none recorded and an equal upstream tree. It reads no mode and no parent rule and never calls the resolver, so a `trail` beam lands with none.
   - The new bullet sits under `## Parent lock` only. The rule and the index line at `PATTERN.md:37` ("decided by landingshed's one resolver") name no exception.
   - Fix: state the exception in that rule, or route the decision through the resolver.
   - Evidence: `internal/landingshed/finalize_mergedbeam.go:22-33,76-78,100-118`; the row `ABeamWithNoRecordedPullRequestWhoseTreeTheUpstreamHoldsLandsWithNoMergeAndNoPullRequest` in `finalize_pr_test.go`, mode `trail`; `internal/dobbyengine/template.yaml:7`.

2. **LOW, consistency**, `internal/beamcli/cli.go:305` and `internal/beamcli/doc.go:235`
   - Summary: the `merge-parent` help still says `lym beam ready` "refuses while the parent holds commits the beam lacks", and the doc says it "refuses while the parent is ahead".
   - Both are now false for a parent ahead by the beam's own squash commit, and for any parent once the pull request is merged with every beam commit. That is the case the task fixes.
   - Evidence: `internal/beamcli/deps.go:489-492`, `internal/beamcli/land.go:406-420`.

3. **LOW, consistency**, `internal/landingshed/finalize_pr.go:173-195` and `internal/landingshed/finalize.go:285-289`
   - Summary: `syncForMergedBeam` now calls `parentPushBlocks` for a landing that merges nothing on GitHub, but the surrounding text was not updated.
   - The doc comment still says it "ends a landing that merges on GitHub". Its halt and transient texts say "GitHub would merge into a base that lacks its landings", though GitHub has already merged.
   - `Finalize.Call` still says "A local landing is never checked", which the equal-tree landing contradicts.
   - Evidence: `internal/landingshed/finalize_mergedbeam.go:136-139`.

4. **LOW, consistency**, `internal/landingshed/finalize_pr.go:734-736`
   - Summary: `mergedButNotPulledReason` tells the operator that a resume "finds the pull request merged and lands through the parent-side merge".
   - For a beam's recorded pull request, the resume now lands through `landMergedBeam`, with no parent-side merge.
   - Evidence: `internal/landingshed/finalize.go:372-375`.

5. **LOW, consistency**, `internal/beamcli/pr.go:146`, `internal/beamcli/cli.go:99` and `internal/beamcli/doc.go:167`
   - Summary: for a merged recorded pull request, `lym beam pr open` still answers "run `lym beam ready <slug>`, after which Finalize lands the beam", and the help and doc say the same.
   - The dobby now flags and lands that beam by itself when the merge holds every beam commit, and `role-beams.md:59` says it "needs no `ready`". The verb sends the orch to the step the task removes.
   - Evidence: `internal/beamcli/dobbybeamland.go`, `askLanding`.

6. **LOW, consistency**, `contracts/orchrole/role-beams.md:127,138-140`
   - Summary: the move procedure treats the flag as proof that `lym beam ready` ran. For a beam on another machine it asks that beam's orch "whether `lym beam ready` ran" and qualifies the beam on a no.
   - The dobby can now set the flag with no `ready` run, so an orch can truthfully answer no for a flagged beam. The moved member would then never start and would block the landing.
   - Fix: ask whether the beam is flagged ready.
   - Evidence: `internal/beamcli/dobbybeamland.go`, `askLanding` calling `markReady`.

7. **LOW, consistency**, `internal/beamcli/land.go:73`
   - Summary: the `landDeps` comment says "Only the pull request verbs and `ready` call them" of a group that includes `MergedLacks`.
   - The dobby's landing read now calls `MergedLacks` through `mergedWithEveryCommit`. The diff edited this same comment block. The sentence also names callers, which `scribe:code-quality` forbids, so dropping it fixes both.
   - Evidence: `internal/beamcli/land.go:399`, and `beamLandReading` in `internal/beamcli/dobbybeamland.go`.

**Tool calls (5)**
1. Grep of yaml, template and json files for the changed terms, plus `cli.go` (`pr open` and `merge-parent` help), `pr.go` (`prStatus`) and the `PATTERN.md` index lines. My context's search covered only `.go` and `.md` files and lacked these help texts.
2. Grep for "already-landed", "parent-side merge" and beam-landing wording. The earlier search used other terms.
3. Grep of tests for the changed notice and refusal texts, and the list of files naming `beam.pull_request`. My context lacked both.
4. `dobbyengine/template.yaml:7`, `role-pull-request.md`, the `stopclass` beam lines and the `beamsetting` mode docs. None had been read.
5. `FinalizePastMerge`, the `ParentHoldsTaskWork` doc in `deps.go`, and a search of stencils, specs, plugins and docs for the beam verbs. These are one hop beyond the manifest.

I created no throwaway repository.
