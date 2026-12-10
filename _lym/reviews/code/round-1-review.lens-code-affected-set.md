```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I traced its callers, tests, docs, rule documents and commit messages, then checked which of them the diff leaves wrong.

**Changes and what each one affects**

- **`lym tenter` mount removed** (`cmd/lym/tentermount.go`, its test, the `clitree_test.go` skip, the `sandbox_coverage_test.go` exclusion, `main.go` hook, run and module list, `docs/overview.md` tenter entry and JSON sentence, `pattern/PATTERN-cli-cobra.md` section). A grep of `.go`, `.md` and `.yaml` outside `.lym`, `_lym` and `.scratch` finds no `lym tenter`, `tentermount`, `inTenterMount` or "Mounted tenter" left. The `PATTERN.md` `PATTERN-cli-cobra` index line never named the mount. **Covered.**
- **`gaterun.NewShellChild` signature** (new `tenting.Confinement` parameter). Its callers are `build.go:130`, `redfirstcheckout.go:314` and `command.go:101`, all updated, and both platform files changed. No other caller exists. **Covered.**
- **`gaterun.Command.Confinement` field**. It is set at `tierrun.go:803`. `farmserve/runner.go` goes through `RunAttempt`, which leaves it zero, as the decision's "farm runs stay as they are" asks. **Covered.**
- **`LYM_GATE_CHILD_` tag no longer reaching processes under tenter.** `gaterun/doc.go` gains the caveat and the change description's Open risks records it. But `internal/gatecli/doc.go` still says every shell's tag is inherited by what it starts and that the verb kills every process carrying it; the diff did not touch that paragraph, so it is now stale. **Not covered** (F1).
- **`shuttle.tenting` key** (`config.go` field and category, `template.yaml`, `config_test.go` default assertion). `TestModules_EveryTemplateKeyClassified` sees the category. Docs: `overview.md` shuttle and gate entries, `gatecli/doc.go`, `shuttleengine/doc.go`, `claudecli/doc.go`. Messages name the key through `configengine.KeyName` or `keyName`, as PATTERN-config-key-names requires. `shuttleengine/doc.go:61` still says the config carries no provider key but `shuttle.deny_python`, which a reader may now find incomplete. **Covered, one NIT** (F4).
- **`lymdirs.TenterGateConfigDirName` (`_tenter-gate`).** It is the one constant, used by `gatecli/tenting.go`, `gatecli/doc.go`, `overview.md:1158` and `template.yaml`. PATTERN-lym-files says a file goes tracked under `_lym` or never-tracked under `.lym`, and `fabriclayout.StructuralCommittedDirs` is `_lym` alone. The new directory at the Bolt root is neither, and no pattern background records it. **Open to judgment** (F3).
- **Launch lines in shuttle** (`launchWithTenter` in `run.go`, `relaunch.go`, `accountrelaunch.go`, `open.go`). `TestRunner_StartsSessionsInTenter` and `TestLaunchInTenter` cover it, and the `Open` doc comment is updated. The `withTenter` fixture seam is in `fixture_test.go`. **Covered.**
- **Where a session's tenter policy lives.** `shuttleengine/doc.go` (diff) says tenter takes the worktree as its start root and reads its policy from there. tenter's `cli/doc.go:11-12` agrees: `_tenter` in the first directory up from the working directory that holds `.git`. The change description's Open risks instead says a session's variables reach the agent only if "the hub's `_tenter/grants.yaml`" keeps them. **Not covered** (F2).
- **`operatorLaunchInTenter` in claudecli.** Its one caller is `runOperatorSession`, and the `claudecli/doc.go` and `overview.md` lines are added. **Covered.**
- **Commit messages and trailers.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer appears in the range. The deleted `TestTenterMount_RunsAsTentersOwnBinary` goes with the feature it tested, so it is no loosened check. The directive declares no PATTERN changes, so "Declared PATTERN changes landed" has nothing to check. No stencil changed. **Covered.**

**Findings**

1. **F1 — MEDIUM, consistency.**
   - Location: `internal/gatecli/doc.go` (paragraph at about lines 712–717, untouched by the diff).
   - Summary: the gate package doc still says every shell's `LYM_GATE_CHILD_&lt;pid&gt;_&lt;token&gt;_&lt;n&gt;` entry is "inherited by what it starts" and that the verb kills every process carrying it. Under a tenter confinement the entry does not pass, so the paragraph is wrong for a wrapped call. `gaterun/doc.go` gained the caveat; `gatecli/doc.go` did not.
   - Evidence: `internal/gatecli/doc.go:712`; diff `internal/gaterun/doc.go` +592–595.
2. **F2 — MEDIUM, consistency.**
   - Location: `_lym/landing/summary.md`, Open risks, first bullet.
   - Summary: the change description names "the hub's `_tenter/grants.yaml`" as a session's policy. tenter reads `_tenter` in the start root, the git root above the pane's working directory, which is the worktree. The diff's own shuttle doc says the same, so the claim misplaces the policy.
   - Evidence: tenter `cli/doc.go:11-12`; diff `internal/shuttleengine/doc.go` +678.
3. **F3 — MEDIUM, design. The handler should judge whether PATTERN-lym-files governs a directory the operator writes.**
   - Location: `internal/lymdirs/dirs.go` (`TenterGateConfigDirName`).
   - Summary: lym now names a directory, `_tenter-gate` at the Bolt checkout root, that is neither tracked under `_lym` nor a never-tracked cache under `.lym`. PATTERN-lym-files' durable/ephemeral rule and `StructuralCommittedDirs` (`_lym` alone) do not provide for it, and no pattern background records the new location or whether it is tracked.
   - Evidence: `pattern/PATTERN-lym-files.md` "Durable and ephemeral state"; `internal/fabriclayout/structuraldirs.go:8`.
4. **F4 — NIT, consistency.**
   - Location: `internal/shuttleengine/doc.go:61`.
   - Summary: "shuttle.yaml carries no provider key but the neutral `shuttle.deny_python`" now sits beside a second neutral key, `shuttle.tenting`, and may read as a complete list.
   - Evidence: `internal/shuttleengine/doc.go:61`.

I created no throwaway repositories.

**Tool calls**

1. Grep for leftover mount references, other `NewShellChild` callers, `PATTERN.md` tenter lines, stencils and `_tenter-gate` in docs: the manifest held no repo-wide search for these.
2. Grep of `deny_python` doc sites, `StructuralCommittedDirs` and the gatecli doc's tenter lines: needed to find docs that list shuttle keys and the structural-directory rule.
3. Read of `internal/shuttleengine/doc.go:56-66`: the manifest held only the diff's hunk of that file, not its Structure paragraph.
