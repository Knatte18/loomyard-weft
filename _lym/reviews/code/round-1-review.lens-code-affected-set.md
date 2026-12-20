```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I mapped what the diff's changes force outside the lines they touch.

**Per change, the set I found:**

1. **`fabricengine.Clean` warp side now excludes the anchor's never-committed structural dirs (`internal/fabricengine/warpclean.go:25-26`).**
   - Production callers: only `internal/preflight/preflight.go:92` (`CheckResolved`). Covered; it gets the wider exemption with no change needed.
   - Test callers:
     - `internal/loomcli/smoke_prebootstrap_integration_test.go:175,198,214` assert `Clean` returns clean. The looser warp side only makes clean more likely, so these still hold. Covered.
     - `internal/preflight/preflight_integration_test.go:436` asserts `Clean(l)` is dirty with `_lym` run state written. That dirt is on the records side, which the change leaves alone. Covered.
   - Docs:
     - The `Clean` doc comment is updated in the diff.
     - `internal/preflight/doc.go:23` is updated in the diff.
     - `internal/preflightshed/doc.go:14` and `internal/preflightshed/preflight.go:238` mention worktree-clean only for ordering. Not affected.
   - Reason wording: `internal/fabriccore/cleanreason.go:13` ("uncommitted code changes: ") is unchanged, and the change needs none. Covered.
   - Rule documents:
     - `pattern/PATTERN-fabric-boundary.md:66-70` makes `.git/info/exclude` the junction-exclusion mechanism and forbids a tracked `.gitignore`. A read-time status pathspec is neither, so there is no conflict. Covered.
     - `PATTERN-lym-files` says only `lymdirs` names `.lym` in a path. The code reaches it through `fabriclayout.StructuralNeverCommittedDirs` → `lymdirs.DotLymDirName`, and the test uses `lymdirs.DotLymDirName`. Covered.
     - `PATTERN-gitrepo-client-boundary`: the status still runs through `gitrepo.Repo.Status`. Covered.
   - Other checks that hold the same "lym's own `.lym` is not code dirt" contract: `verifytree.DirtyPaths` and its users still run a bare `git status --porcelain -z`. Not covered; see finding 1.

2. **`internal/preflight/doc.go`, new sentence on the code-side `.lym` skip.** No stencil or spec quotes this package doc. Covered.

3. **New test helper `assertCodeSideDotLymIsExempt` and its calls in `TestHub` and `TestCheckResolved_LymOwnStateIsExemptBelowASubpathAnchor`.**
   - It writes `info/exclude` directly with `os.WriteFile`. Other integration tests already do the same (for example `internal/preflightshed/preflight_integration_test.go` and `internal/heddleengine/seam_integration_test.go`), and the fabric-boundary mutator rule covers lym's own code, not tests. Covered.
   - It uses `fabriccore.ExcludePattern` and `fabriccore.WithoutExcludeLines`, which are existing exported helpers, and adds the `fabriccore` import. Covered.

4. **Commit messages and PATTERN changes.**
   - Commit `0e08e2fd` carries `Root-Cause:` and names the missing pathspec in `Clean`. The diff touches that defect.
   - There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
   - No PATTERN changes are declared, and the diff does not edit `PATTERN.md`. Nothing to land.

**Findings:**

1. **MEDIUM, design. Location: `internal/fabricengine/warpclean.go:25`.**
   Preflight now exempts the code-side `.lym`, but the other cleanliness checks a run reaches later do not:
   - `verifytree.DirtyPaths` runs a bare `git status --porcelain -z` (`internal/verifytree/verify.go:398-404`).
   - `verifytree.Verify` returns `StatusDirty` on any entry (`internal/verifytree/verify.go:465-470`).
   - The loom gates call the same function (`internal/loomshed/cleangate.go:22,45`, `internal/loomshed/verifygate.go:150`).
   - So do the landing and sampler dirty checks (`internal/loomcli/landingdeps.go:567`, `internal/loomcli/samplerwiring.go:88`) and webster (`internal/websterengine/gitwrap.go:861-870`).

   With the `.lym` exclude line missing, a run now passes Preflight and then stops with `?? .lym` at its first verify or clean gate. The behaviour the diff gives Preflight is left inconsistent in its siblings.

**Tool calls:**
1. grep for `fabricengine.Clean` test callers and for files naming worktree-clean or "uncommitted code changes": the manifest held only the production caller.
2. grep of the `preflightshed` docs, `cleanreason.go`, `report.go`, the `fabricengine` doc and `PATTERN-fabric-boundary.md` for `Clean`/`exclude`/`.lym`: to find docs and rules describing the changed behaviour.
3. Read `PATTERN-fabric-boundary.md:60-74`, `cleanreason.go` and the preflight `.lym` mentions: to check the Excludes rule's text and the reason wording.
4. grep for tests that write `info/exclude`, and for the scope of the `PATTERN-gitrepo-client-boundary` rules: to judge the test's direct write to the exclude file.

I created no throwaway repositories.
