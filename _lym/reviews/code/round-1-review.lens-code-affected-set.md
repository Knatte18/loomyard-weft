```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed output, file shape, helper or comment, I traced what reads or asserts it.

**Per change, the set found and whether it is covered**

1. **Subtests folded into three flows; step names now live in `flowStep` literals, not `t.Run` names.**
   - Readers outside the test file: none. A repo-wide search for the old subtest names, and for `TestHeddleCLI/`, finds them only in `internal/heddlecli/cli_integration_test.go`.
   - `docs/benchmarks/test-package-cost-ranking.md:79` gives heddlecli's 283/283 and 19 tests. The doc calls itself a measurement report (line 3), which the prose rule exempts. Covered.
   - PATTERN-test-speed (test count against the merge base): top-level and subtest count drops, and `tiergate.Require(t, 1)` is unchanged. Covered.
2. **New helpers `flowStep`, `runFlow`, `removeAgentFiles`, `agentFiles`, `pairAnchor`.**
   - All are used in this file only, and all live in a `_test.go` file. PATTERN-test-only-code and PATTERN-test-isolation (shared support in `internal/testkit/<kit>/` applies only to cross-package support) are covered.
   - Nothing under `internal/testkit` already has a flow helper.
   - The pilot's `spawnStepRunner` (`internal/ideengine/spawn_scenario_integration_test.go:20`) is package-local too, so there is no shared helper to reuse. Covered. Whether its shape departs from the pilot's is left to the handler's focus item.
3. **Fixture change: `Shape{Anchor:"backend"}` and the `Pairs` template are replaced by `AddPair` plus `ReanchorPair` to `backend` on the prime-anchored hub.**
   - This changes the shared exclude file's shape. `ReanchorPair` → `WireJunctionsWith` → `seedWarpExcludeLines` (`internal/fabricengine/junction.go:117`) and the pair's renders add `/backend/<path>` lines. They come from `fabriccore.WarpExcludeLines` (`internal/fabriccore/excludelines.go:119-125`), each newline-terminated (`excludelines.go:84`).
   - Readers of that file:
     - `RenderChoosesAnExistingWorktree`: updated to compare the whole file (commit 6d32c9e). Covered.
     - `stripExcludeLines`: exact-match strip, so it keeps the anchored lines. Its doc is unchanged (see finding 2).
     - `RenderSeedsAndWritesThePrime`: not updated, now masked (see finding 1).
4. **`seedStore` doc now says it holds "only the entries ... replacing any store there".**
   - It calls `heddleengine.Save` with a fresh store, which matches. Covered.
5. **File header line on worktree choice, anchor, exclude seeding and warnings, and the "ordered flows each copy one prime-anchored hub" line.**
   - All three flows call `CopyHub(Shape{Anchor:"."})`. Covered.
6. **Commit messages.**
   - Neither commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer.
   - The changed check in `RenderChoosesAnExistingWorktree` is not loosened: a seeded prime line still changes the file. Covered.
   - 8d91ced claims "Every rule the subtests checked is a step of a flow." Finding 1 contradicts this.
7. **Declared PATTERN changes:** the directive declares none. Nothing to land.

**Findings**

1. **BLOCKING — design — `internal/heddlecli/cli_integration_test.go`, step `RenderSeedsAndWritesThePrime`, the exclude assertion (diff part 2, lines 556-564).**
   - Summary: the step's check that the prime's exclude lines were seeded can no longer fail, because earlier steps left `backend`-prefixed lines that satisfy it.
   - The step asserts `strings.Contains(exclude, "/"+excluded+"\n")` for each of `CLAUDE.local.md`, `AGENTS.override.md` and `.heddle`. Earlier in the same flow, the pair at `backend` seeded `/backend/CLAUDE.local.md\n`, `/backend/AGENTS.override.md\n` and `/backend/.heddle\n`. Evidence: `internal/fabricengine/junction.go:117`, `internal/fabriccore/excludelines.go:119-125` and `excludelines.go:84`.
   - `stripExcludeLines` removes only exact `/<path>` lines, so it keeps the anchored ones (test file, the `stripExcludeLines` body). Each anchored line contains the asserted substring.
   - So the step passes even if the render seeds nothing for the prime. That drops a rule the deleted `RenderSeedsAndWritesThePrime` subtest checked, against the scope's "Keep every rule the deleted tests checked". It also falsifies the commit message of 8d91ced and the summary line "Every rule the 19 subtests checked is still checked".
   - Fix: match whole lines (split on `\n` and compare `strings.TrimSpace(line) == "/"+excluded`), or compare against the exclude content captured before the render.
2. **LOW — consistency — `internal/heddlecli/cli_integration_test.go`, `stripExcludeLines` doc comment.**
   - Summary: the comment says the helper removes "the exclude lines fabric seeded for the rendered paths", but in the third flow fabric also seeded anchor-prefixed lines for those paths, and the helper keeps them.
   - Evidence: the comment and the `strings.TrimSpace(line) == "/"+excluded` match in the helper. The step comment at diff part 2, lines 496-497 already states this behaviour.
   - Fix: the comment says it removes the root-level `/<path>` lines only.

Tool calls:
- Searched the repository for the old subtest names, heddlecli docs and testkit flow helpers: the manifest held no references to the test outside its own file.
- Read the heddlecli row and status of the ranking doc, and the test-count and baseline rules of `pattern/PATTERN-test-speed.md`: the background file was not in context.

No throwaway repository was created.
