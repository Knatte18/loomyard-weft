```yaml
lens: code-affected-set
outcome: reported
```

The code-affected-set lens found one finding, at MEDIUM: the repository's rule documents for config layers now contradict each other. Every other change's set is covered.

**Per change, the set found:**
- **Lookup chain.** `LookupWithSource` now ends at the prime, then the template; the `TaskSettingChain.Board` field is gone and `HubWideSource` became `TemplateSource`.
  - Callers: `hubgeom.TaskSettingChain`, `hubgeom.readBeamSetting`, `landingshed` deps (doc), `loomcli.pullRequestModeSeam` (doc).
  - Tests: dobbyengine tasksetting and config tests, hubgeom tasksetting and beammodes integration tests.
  - Docs: dobbyengine doc.go and tasksetting.go header, `pattern/PATTERN-config-layers.md` §Per-task beam settings, `docs/overview.md:1405`, which is still correct ("from the run's worktree up").
  - No remaining reference to `HubWideSource` or `.Board` in internal, contracts or docs. Covered.
- **Settings table source text.** `(hub-wide)` became `(default)`.
  - boardengine `beammodes.go` and `doc.go`. No test, stencil or overview text asserts `(hub-wide)`.
  - The only remaining mentions are in `docs/research/bolt-readme-settings-study.md`, a research record, so not flagged. Covered.
- **Ways forward that named `--layer default` for `pull_request`.** Updated in `fabricengine/pushclassified.go`, `landingshed/finalize_pr.go`, `dobbyengine/reinterpret.go` and the tests asserting them (`finalize_pr_test`, `prreview_test`, `reinterpret_test`).
  - No `--layer default` remains beside any per-task key in Go, Markdown or YAML outside research. Covered.
- **`DefaultDenied` refusal and seed.** configreg field, configcli `setHubWide`, `copyStagedToHub` and `doc.go`, configsync `sparseSeed` and its doc, `PATTERN-config-layers` background. Covered.
  - `configcli.go`'s help text (around line 515) states no per-key refusal, so nothing in it is stale.
- **Template comment for `pull_request`.** Updated. The other per-task keys say "decided like beam.pull_request", so they follow it. Covered.
- **Reconcile move step.** `hubreconcile` `doc.go`, `walk.go` and the doc comment of `reconcileHubWide`, plus the background's per-task section. Partly covered: see the finding.
- **Commit messages.** The claims in 706d073 and 3adc3f7 match the diff. The `Pattern-Departure` trailer on a37cae2 is judged in the finding.

**Findings:**

1. **MEDIUM, consistency.** Location: `pattern/PATTERN-config-layers.md:155` and `PATTERN.md:16`.
   - **Summary:** These lines still say a meaning change ships a reinterpretation, which only the walk applies, once per hub behind its board marker. The diff's move is such a meaning change made by an unmarked walk step on every walk. The carve-out appears only in the per-task section (lines 140–141), so the entry's own rule line contradicts its background.
   - **Departure trailer:** The trailer on a37cae2 names `PATTERN-config-layers`. That entry requires the reinterpretation way rather than forbidding it, and it does not forbid the answer key's "moves … once" either. So the trailer explains a break from the rule, not a difference the entry forces.
   - **Fix:** Add the exception to the Config-reinterpretation rule line and to the `PATTERN.md` one-liner, or move the step into a form the rule allows.
   - **Evidence:** `pattern/PATTERN-config-layers.md:155` (unchanged rule line) against lines 140–141 (added); `PATTERN.md:16`; the a37cae2 commit body.

**Tool calls:**
1. Grep for "hub-wide" mentions tied to beam settings, to find leftover docs, stencils and code outside the diff.
2. Grep for `--layer default` beside the per-task keys and for "hub default" phrasings, to find stale ways forward.
3. Read the `configcli/doc.go` refusal lines, `docs/overview.md`'s chain text and any remaining old symbol names, to check doc and caller leftovers.
4. Grep the docs and rule files for the lookup's symbols, plus the `PATTERN.md` line, to confirm which rule texts describe the changed behaviour.
5. Read `docs/overview.md:1403-1410`, to judge its description of the per-task lookup.
