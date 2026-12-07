```yaml
lens: code-affected-set
outcome: reported
```

This fork owned the code-affected-set lens: what the diff's changes force outside the lines it touches. It found no findings.

Per change, the set found:

- **`Deps.Board` returns `boardengine.Config` in place of `Vocabulary`** (`internal/autonomyengine/module.go:59`).
  - Production caller `internal/beamcli/dobbyautonomy.go:84` (`moduleBoard`): updated in the diff.
  - Test caller `release_test.go`: updated.
  - No other implementer or caller of the signature: grep for `Board: func`, `deps.Board` and the old signature finds only these.
  - Covered.
- **`planReleases` takes `bundledFixes`.** Its one caller, `releaseDrafts` (`release.go:176`), is updated, and no test calls it directly. Covered.
- **New key `board.bundled_fixes_project`** (`Config.BundledFixesProject`, `BundledFixesProjectKey`, `template.yaml`, cross-pair category):
  - The template test row is added.
  - `docs/overview.md:504` lists it beside the board's other keys.
  - Older binaries only warn about the unknown key (`configengine/config.go` `warnUnknownKeys`) and never refuse it, so no reader breaks.
  - PATTERN-config-key-names: every new prose mention names the key in full, and Go names it through the constant.
  - PATTERN-config-layers: a new key with an empty template default is no meaning change and no key move, so it needs no reinterpretation or move table.
  - Covered.
- **The release exception for the bundled-fixes project.** Every other statement of the rule:
  - `docs/overview.md:2316`: updated.
  - The `autonomyengine` package doc (`doc.go:53`): updated.
  - The `planReleases` doc comment (`release.go:37`): updated.
  - `internal/heddleengine/board-policy.md:55` ("A project releases all its draft members at once"): this is about the board's own project release and raddle, which the diff leaves unchanged and the summary says stays so. It is no contradiction.
  - `contracts/orchrole/role-autonomy.md`, `contracts/stencils/autonomy/*.md` and `pattern/`: no statement of the release-through-project rule remains.
  - Covered.
- **Triage wording: "hub's board rules" changed to the key.** Every statement of the triage project rule:
  - `contracts/orchrole/role-triage.md:45` and `contracts/stencils/beam/beam-template-triage-agent.md:46`: both changed.
  - No other copy in `docs`, `heddleengine` or `contracts`.
  - The named `lym config board --print` is denied by no guard: the read-only lym row is installed only for read-only launch specs such as the answerer's, and no deny list holds `lym config`.
  - Covered.
- **Commit messages and departures.** One commit in the range, with no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: the change adds a feature and removes no assertion.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.

Findings: none.

Tool calls:
1. grep for `Board:`, `planReleases` and `moduleBoard` callers plus release-rule wording in contracts and docs: the manifest lacked the callers outside `release.go`.
2. grep for `moduleBoard`, `deps.Board` and the signature, plus release and project wording in the role, policy and stencil files, plus docs naming board keys: to confirm the full caller set and find other statements of the rule.
3. Read `board-policy.md` lines 26–58, plus grep of role and autonomy stencils for "bundled" or "board rules", plus `default_recipe` mentions: to check the policy's project-release statement against the exception.
4. grep of `pattern/`, `PATTERN.md` and specs for the release rule, plus leftover `Vocabulary` uses in `autonomyengine`: to check the rule documents and stale references.
5. grep for "kept note" in docs, heddle and contracts: to find any other statement of the triage project rule.

No throwaway repository was created.
