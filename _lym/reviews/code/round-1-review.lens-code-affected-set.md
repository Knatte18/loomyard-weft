```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what each change in the diff forces outside the lines it touches. I found nothing the diff leaves wrong.

**Per change, the set found and whether it is covered:**

- **Listed runs: explicit targets read from the worktree root** (`withRerootedTargets` and `targetsIn`/`rerootTarget` in `internal/gatecli/targetpath.go`; the call site at `run.go:180`).
  - Readers of `run.invocations[].targets` downstream of the plan: `greenRun.subtract` (green.go 520–580), the budget step's `narrowToPackages` (budget.go 368–395), farmattempt.go:337, emptytier.go:85 and tierrun.go:805. All run after the reroot, so each sees the targets as read. Covered.
  - Readers that keep the typed form on purpose: the targets refusal in `planTierRuns` (tiers.go:238), `tierSite` (run.go:907) and `tmuxTierRefusal`/`namesPackage` (run.go:437–457). Each only labels the call or counts its words. Covered.
  - Docs: the explicit-targets paragraph in doc.go (diff) and the `scopeInvocations` comment (tiers.go:333–334). The comment still says only where the run happens, which stays true. Covered.
  - docs/overview.md:1301 gives only the call's synopsis and states no path rule. Covered.
  - The language-hub docs (python-hub.md:35, typescript-hub.md:37) describe narrowed runs, not explicit targets. Not affected.
  - Test: tiers_test.go:268 keeps its row "explicit targets run verbatim in the -C directory". With `-C` the targets still go in as typed, so the row stays true. Covered.
- **Marked scope reads targets the same way** (`only.go:94`). Readers are `PlanMarkedScope`'s `SlashTargets` and `TargetsText` and `narrowedLine`. The narrowed line now prints the targets as read, which matches what was matched. stepsdoc.go:129 (diff) describes the rule. Covered.
- **The `--guards` importer vet compares against the targets as read** (changereach.go:148). The only reader is `packagesOutside`. `withOnlyTests` scans the module only and does not read targets. Covered.
- **`-C` flag help text** (cli.go:145). A repo-wide search for the old text finds no test, golden or doc that quotes it. Covered.
- **Research report preamble and index entry** (the README and area-trial-lyt-steps-4-7.md). PATTERN-research-preamble wants the preamble and the index entry updated together, and both carry the same added line. Covered.
- **Stencils and specs:** a search of the stencil directories and `_bolt/_lym/specs` for wording about tier-dir or relative package paths found nothing.

**Repository rules:**
- PATTERN-file-length: every touched file is under 1000 lines (run.go is 981), and no gatecli file is on the ratchet in cmd/lym/filelength_test.go.
- PATTERN-test-only-code: the new functions are reachable from `runTest`.
- No PATTERN changes were declared.
- Commit messages and departures: there is no `Pattern-Departure:` or `Loosened-Check:` trailer, and no existing check was loosened. The `Root-Cause:` trailer is the scope and correctness lenses' to judge.

**Findings:** none.

**Tool calls:**
1. Grepped docs, pattern and gatecli for "verbatim" and "explicit targets": to find docs or tests outside the diff that describe target handling.
2. Grepped docs for `-C` and tier-dir wording: the same reason, for the flag and tier-dir descriptions.
3. Read docs/overview.md 1298–1306 and the "explicit targets" lines in dotnet-hub.md: to check that the matches do not contradict the new rule.
4. Grepped stencils and specs, plus other readers of `scopeForm`: to cover stencils and the code paths that use the run's scope form.
5. Ran `wc -l` on the touched files and looked for a ratchet list: to check PATTERN-file-length.
6. Grepped the ratchet map and the old `-C` help text: to confirm no gatecli file is ratcheted and nothing asserts the help text.

I created no throwaway repositories.
