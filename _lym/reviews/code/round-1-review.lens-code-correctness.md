```yaml
lens: code-correctness
outcome: reported
```

## Lens code-correctness: findings

No findings. Every Go function and branch the diff adds or changes gives the right result on the cases I ran, error paths included.

**`descriptionRulesCmd` / `descriptionRulesHub`** (`internal/loomcli/descriptionrules.go`)
- Correct when `lymcwd.CwdFrom` fails: the error is returned, and `specverb.Command` prints it as the JSON error envelope and exits nonzero.
- Correct when the cwd is outside any hub worktree: `lymcwd.Resolve` fails and the error carries a way forward. This matches `beamcli.hubOfCwd`.
- Correct when run inside a worktree, including the beam describer's pane, which sits at its anchor (`shuttleengine/run.go` `NewRunner` paneCwd = anchorPath): `HubPath` resolves to `fabriclayout.SpecsDir(hub)` and `loom-final-summary-spec` is read.
- Correct when the spec file is missing: `stencilstore.Read` errors and the error envelope is printed.
- Correct with positional args: `cobra.NoArgs` refuses them.

**`resolvePersistentPreRun`, new `descriptionRulesVerb` skip** (`internal/loomcli/cli.go:311-314`)
- Correct for `description-rules` run in a hub worktree: reconcile runs through `lymcwd.Resolve`, then the verb returns before arming, so no loom run is needed.
- Correct when the cwd is not a git repository: reconcile is skipped, and the early return comes before the `err != nil` abort. The verb's own `CwdFrom`/`Resolve` then reports the failure. Same flow as `output-paths`.

**`RenderConflictPrompt`, `stencilstore.Read` → `ReadForEngine`** (`internal/mergeresolve/spec.go:99`)
- Correct for the conflict stencil with its `loom-fragment-tooling-names` include: the fragment is written in place without its leading comment, so `stencil.Fill` no longer meets a bare `{{template}}` action.
- Correct with an empty engine (the parity test passes the env's engine, and a caller could pass ""): neither the stencil nor the fragment includes an engine block, so `readInclude` never reaches its `engine == ""` refusal.
- Correct when the fragment is missing from the hub's stencils directory: an error naming the stencil and the way forward (`lym stencil sync`) is returned to the spec builder.

**`LoomFinalSummarySpecName` / registry entry** (`contracts/specs/specs.go`)
- Correct: the constant equals the old literal, so the registry key and the deployed path are unchanged.

**`lymReadOnlyAllowed["loom"]`** (`internal/shellguard/readonly.go:35`)
- Correct for `lym loom description-rules` in a read-only session: the word is lowercase letters and dashes, which `notWordPattern` relies on. The subcommand-alternative excludes it, so it passes.
- Correct for `lym loom description-rulesx` / `lym loom validate-description`: these are other words, so the row still refuses them.

**`TestLoomRubrics` seeding loop** (`contracts/stencils/rubric_test.go`)
- Correct for every registered name, engine-block names such as `engine/claude/...` included: `stencilstore.Path` maps a name containing "/" to `&lt;name&gt;.md`, so the rubric's fragments resolve.
- The ignored `ok` from `Default` is safe, because the names come from `Names()`.

**`ownedBy` and the new `jobPhraseRows`** (`contracts/stencils/jobtexts_test.go`)
- Correct for owners `loom-final-summary-spec` and `raddle-proposal-spec`: these are spec registry names, and `jobTexts` keys specs by registered name, so the owner matches.
- Correct for a phrase found in any other text: `owns` returns false, so the scan fails.

**`TestStencils_MarkerPositions` anchor move** (`contracts/stencils/markers_test.go`)
- Correct: `{{.decision_record_path}}` and `{{.support_log_path}}` stand under `## Step 5 — Write the three output files` (`loom-template-discussion.md:143`).

Tool calls (one):
1. Grepped the callers of `RenderConflictPrompt` and the conflict stencil's engine-block includes. The manifest held neither the engine value its callers pass nor whether that stencil includes an engine block.

No throwaway repositories were created.
