```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what else calls, reads or asserts it and is now wrong.

**What each change touches, and whether the diff covers it**

1. **`hubWriteGuard` / `refuseHubWrite` / `hubWriteRefusal` now take the module.**
   - Production callers: `editOne` and `setModule` on the default and machine layers, `dispatch`, `realHubWriteGuard`, `runConfig`, `runMenu` (reaches the guard through `editOne`, menu.go:78), `runPreset`/`applyPreset`, `runReconcile`/`reconcileDefaultLayer`.
   - Tests: `TestDispatchHubWideBoard`, `TestDispatchLayers`, `TestApplyPreset`.
   - Covered: every one of these is updated.
2. **New refusal message for creel writes.**
   - It names its keys through `creelconfig.KeyName`, which satisfies `PATTERN-config-key-names` (PATTERN.md:23), and it names a way forward.
   - The new `TestDispatchLayers` row asserts it.
   - Covered.
3. **`creelconfig` constants exported (`configModule`→`Module`, `trustedHubsKey`→`TrustedHubsKey`).**
   - A grep of `internal/creelconfig/` for the old names finds nothing left.
   - Covered.
4. **What `creel.sandbox_hubs` grants is narrowed: a permitted run is refused creel.yaml.**
   - Updated by the diff: configcli/doc.go, sandboxhub package doc, the `Config.SandboxHubs` field comment, docs/overview.md.
   - Left unqualified, and not covered:
     - stencils: loom-template-discussion.md:123-126, loom-template-plan.md:56-58, loom-rubric-discussion-review.md:78-81, loom-rubric-plan-review.md:83-86
     - plugins/ly/skills/board/SKILL.md:153
     - the runtime warning string at internal/boardengine/outsidesteps.go:79, and that file's comments at lines 4 and 56
     - internal/boardengine/doc.go:516-517
     - internal/boardcli/doc.go:54
     - internal/creelconfig/doc.go:17
     - internal/creelconfig/template.yaml:5
5. **Commit messages and departures.**
   - The range's one commit, c3948c3ac, carries no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
   - The directive declares no PATTERN changes, so there is nothing to land.

**Findings**

- **F-A1** — MEDIUM, consistency.
  - Location: `contracts/stencils/loom/loom-template-discussion.md:123-126`, `contracts/stencils/loom/loom-template-plan.md:56-58`, `contracts/stencils/loom/loom-rubric-discussion-review.md:78-81`, `contracts/stencils/loom/loom-rubric-plan-review.md:83-86`.
  - Summary: the discussion and plan stencils still tell agents "A hub so listed takes the write from the run in that hub's prime worktree" for every hub-wide module.
  - Effect: a discussion or plan can hand the run a write of a sandbox's `creel` config, which the guard now refuses. The two review rubrics also no longer flag such a decision or card.
  - Evidence: those lines, against the new branch at `internal/configcli/hubwide.go:88-91`.
- **F-A2** — LOW, consistency.
  - Location: `internal/boardengine/outsidesteps.go:79`, plus the same file's comments at lines 4 and 56, `plugins/ly/skills/board/SKILL.md:153`, `internal/boardengine/doc.go:516-517`, `internal/boardcli/doc.go:54`, `internal/creelconfig/doc.go:17`, `internal/creelconfig/template.yaml:5`.
  - Summary: the board's steps warning, the board skill, the package docs and the creel template comment still say a run may write a listed hub's hub-wide config, with no creel exception.
  - Inconsistency inside the diff: it updated the `SandboxHubs` field comment in `creelconfig/config.go` but not the doc.go or template.yaml statements in the same package.
  - Evidence: those lines, against `internal/creelconfig/config.go:46` as the diff leaves it.

**Tool calls**
1. Grep of md, yaml, tmpl and txt files for statements of the sandbox grant, and of creelconfig for the old constant names. The manifest covered only Go files and a few docs.
2. Grep of the stencils, the board skill and the sandbox docs for sandbox-hub lines. I needed their wording.
3. Read of the stencil and skill passages in context, to judge whether each is wrong.
4. Grep of the outsidesteps warning string and the PATTERN config-key-names entry. The manifest had only the comment lines of outsidesteps.go, not the runtime string.

I created no throwaway repositories.
