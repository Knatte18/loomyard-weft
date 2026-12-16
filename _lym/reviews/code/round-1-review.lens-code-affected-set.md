```yaml
lens: code-affected-set
outcome: reported
```

Lens task: code-affected-set. For each change the diff makes, find what calls, reads or asserts it, and report any member it leaves wrong.

**Per change, the set found, covered or not**

1. **`pattern.Directive` gains `anchorPath`.**
   - Every production caller passes an anchor: burler, darn, gatefixer, loomengine ×4, operatoragent, sampler, bouncer, weaver, webster ×3. Covered.
   - Test callers in `pattern_test.go`, `merriambase_test.go` and `spec_test.go` are updated. Covered.
   - Test constructions that leave `AnchorPath` empty (`shuttleparity/producers_test.go`, `weaverengine/render_test.go`, `operatoragent/spec_test.go`) fall back to the root. Covered.
   - The six directive stencil banners and pointers are updated. Covered.
   - `docs/overview.md` is updated. Covered.
   - `websterengine/geometry.go:27` still says WorktreeRoot holds PATTERN.md. **Not covered (F1).**
2. **`patternlint.Lint`/`BaseAt` gain an anchor; `loomshed.PatternBaseReader`, `NewVerifyGate` and `PlanContext.AnchorPath`.**
   - Callers in gatecli, loomcli lintpattern/validate, shedrecipe entries_gate/entries_gatefixer, the verifygate tests, `webstercli` parity and `lintfamily` are updated. Covered.
   - `patternlint/doc.go` and the `verifygate.go`, `patternplan.go` and `plancontext.go` field docs are updated. Covered.
   - `loomshed/plancontext.go:85` still says the findings read worktreeRoot's PATTERN.md. **Not covered (F2).**
3. **`computeOverlap` takes `patternDirs`; `landingshed.Deps.AnchorPath`.**
   - `finalize.go`, `landingDeps` and `mergerecord_test` are updated. Covered.
   - The import allowlist in `seam_enforcement_test` is updated. Covered.
4. **`raddleBoardContext` reads via `ReadOverview`.** Doc updated. Covered.
5. **`hardenshed.SandboxRoot(anchorPath)`.**
   - hardencli `resolveTarget`, `HardenReapDeps` and the hardencli integration test are updated. Covered.
   - `fabriccli` doc, roleguard comments and the refusal text are updated. Covered.
   - `hardenshed/doc.go:72` still says SandboxRoot derives the root from the worktree root. **Not covered (F3).**
   - The hardencli Short/Long help ("the worktree's sandbox root") stays neutral. Covered.
6. **Pair teardown clears at the anchor.**
   - The `sandboxclear.go` doc is updated. Covered.
   - The clear-failure way forward at `teardown.go:498-501` still names the worktree root. **Not covered (F4).**
   - `sandboxclear_integration_test.go` only drives a root-anchored worktree; that coverage gap is the correctness lens's or the handler's, so it is noted but not reported here.
7. **PATTERN rule documents.**
   - `pattern/PATTERN-lym-files.md` gains the anchor bullet. Covered.
   - The directive declares no PATTERN changes, so "Declared PATTERN changes landed" raises nothing.
8. **Commit trailers.**
   - `194889e` carries `Loosened-Check: TestPlanTable`. The flipped row is a behaviour change the goal asks for, and the trailer names it with a cause. Covered.
   - No `Pattern-Departure:` trailers.

**Findings**

- **F1** — LOW, consistency, `internal/websterengine/geometry.go:27`
  - The `WorktreeRoot` doc still reads "the directory holding `.git`, PATTERN.md and go.mod".
  - The diff now reads PATTERN.md at `PaneCwd` first (`merriambase.go:77`, `render.go:233/461`), so the root is only the fallback.
  - Evidence: `geometry.go:27` as grepped; `merriambase.go:77`.
- **F2** — LOW, consistency, `internal/loomshed/plancontext.go:85`
  - The `planContextFindings` doc still says the PATTERN findings "read worktreeRoot's PATTERN.md".
  - `patternPlanFindings` now reads `pc.AnchorPath` first (`patternplan.go:46`).
  - Evidence: `plancontext.go:85`; `patternplan.go:46`.
- **F3** — LOW, consistency, `internal/hardenshed/doc.go:72`
  - The package doc still says "SandboxRoot derives that root from the worktree root".
  - The diff changed `SandboxRoot` to take the anchor (`sandbox.go:22-25`), and its own doc now says the root lies at the anchor.
  - Evidence: `hardenshed/doc.go:72`; the `hardenshed/sandbox.go` diff hunk.
- **F4** — MEDIUM, design, `internal/pairteardown/teardown.go:498-501`
  - The clear-failure refusal's way forward says to run `lym harden sandbox clear` in `fabricengine.WorktreePath(t.prime, req.Slug)`, the git worktree root.
  - The diff moved the clear to the pair's anchor (`sandboxclear.go:22-36`). In a subfolder-anchored hub the strict cwd gate refuses that verb at the root, as the summary itself says.
  - So the refusal names a step that cannot succeed, which goes against `PATTERN-refusal-way-forward`.
  - Fix: name `lymcwd.NamedWorktree(...).AnchorPath()`, as `clearWorktreeSandbox` does.
  - Evidence: `teardown.go:498-501`; `sandboxclear.go:22-36`; the summary's sweep section.

**Tool calls**

1. A grep across internal, contracts, docs and pattern for PATTERN.md mentions next to root/worktree, to find stale docs outside the diff that my context lacked.
2. A grep for sandbox-root and harden-sandbox mentions next to "worktree", to find stale docs and messages for the `SandboxRoot` change outside the diff.
3. A read of `teardown.go:490-505`, `hardenshed/doc.go:66-76` and `plancontext.go:80-88`, to confirm the three hits from the greps in context.

I created no throwaway repositories.
