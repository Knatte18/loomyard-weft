```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a board-entry goal point and checked each goal point for a change that builds it.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries. The goal points come from the board entry's `## Idea`:
- **G1:** heddle gains a skill target. The shipped layer holds lym's general policy, and the repository layer adds or overrides rules for the hub.
- **G2:** `ly:board-policy` moves into heddle as the first such skill, so a hub changes its board policy with `lym heddle` and no release.
- **G3:** the motif rule is the first repository entry.

**Per change**
- **C1, skill target rendering:**
  - Hunks: `target.go` (`Skill`, `SkillDescription`, the `board-policy-skill` row, `BoardPolicySkillFile`), `render.go` (`skillFrontmatter`, `renderedByHeddle`, the frontmatter ahead of `Marker`), `overview.go` `placeReach`, and the `heddleengine/doc.go` paragraph.
  - Traces to: G1.
- **C2, the board policy as a shipped entry:**
  - Hunks: `board-policy.md`, which carries the old `SKILL.md` text plus the "hub rule wins" sentence (G1's "overriding"). `shipped.go` adds `BoardPolicySlug` and `boardPolicyOrder`, and generalizes `withGlossary` to `withMarkdownEntries`, a refactor the second markdown entry forces. The new skill description adds "this hub's own rules after lym's".
  - Traces to: G2, with G1 for the override sentence.
- **C3, removing the plugin skill:**
  - Hunks: the deletion of `plugins/ly/skills/board-policy/SKILL.md` and its `INDEX.md` row.
  - Traces to: G2.
- **C4, sessions load `board-policy`:**
  - Hunks: the `agentconfig/template.yaml` orch list, the `board` button in both reed templates, `orch-role.md`, `docs/overview.md`, and `reedengine/config_test.go`.
  - Traces to: forced by C2 and C3.
- **C5, Codex resolves bare project skills:**
  - Hunks: `skillload.go`, `codexengine.go`, `manifest.go`, `codexengine/doc.go` and `skillload_test.go`.
  - Traces to: forced by C4. A Codex session would otherwise report `board-policy` unknown, against `PATTERN-engine-parity`.
- **C6, renaming the skill in hub config:**
  - Hunks: `agentconfig/reinterpret.go` and its test, `reedengine/reinterpret.go`, `configreg.go` (agents and reed rows), and `agentconfig/doc.go`.
  - Traces to: forced by C4, through the PATTERN-config-layers reinterpretation rule.
- **C7, the warp exclude list:**
  - Hunks: the new path in `fabricengine/template.yaml`, `AddTemplateExcludePaths` and its test, the `configreg` fabric row, and `fabricengine/doc.go`.
  - Traces to: forced by C1, per the existing `PATTERN-heddle-instructions` background: a new file target joins the template's exclude list, and a hub with its own list gains it through a reinterpretation.
  - Only partly forced: see finding 2.
- **C8, test fixtures and listings:**
  - Hunks: the `render_test.go` case and written-file lists, `render_integration_test.go`, the `store_test.go` row, and `cli_integration_test.go`.
  - Traces to: forced by C1 and C2.
- **C9, docs, help and rules:**
  - Hunks: the `heddlecli/verbs.go` help, `heddlecli/doc.go`, and the bullet in `pattern/PATTERN-heddle-instructions.md`.
  - Traces to: forced by C1 and C2.

**Per decision**
- **G1:** C1, plus C2's override sentence.
- **G2:** C2 and C3, with C4 to C9 forced.
- **G3:** no change builds it.

**Findings**

1. **MEDIUM, class `scope`.** Location: `internal/heddleengine` (the `board-policy-skill` target). The motif rule (G3) is not landed; the change description defers it to a `lym heddle set motif-threshold …` after deploy.
   - Evidence: `_lym/discussion/decision-record.md` `## Goal`, the line "The motif rule above is the first repository entry". `_lym/landing/summary.md` `## Design decisions`, the last bullet, which says the rule "can only be set once a binary holding the `board-policy-skill` target is deployed".
   - The deferral is the writer's own call; no `Added after Discussion` entry records it.
   - The rule is hub data in Bolt's `heddle.json`, so the code diff cannot carry it. The handler may refile this as a `decision` finding deferred to the parent, who would accept the post-deploy step or file a board note.
2. **LOW, class `scope`.** Location: `internal/fabricengine/reinterpret.go:43-50` (`AddTemplateExcludePaths`).
   - The reinterpretation appends every template path a hub's own `warp_exclude` lacks: `AGENTS.override.md`, `.heddle` and `.claude/settings.local.json` as well as the skill's file. The skill's path is the only one this change adds to the template.
   - This carries hubs across earlier template additions too, which no goal point asks for. One example is `.claude/settings.local.json`, added in `72390eb38` with no reinterpretation.
   - Evidence: `reinterpret_test.go:27-28`, where the `OwnListLacksPaths` row expects all four paths appended. `fabricengine/template.yaml:3`, which carries the earlier paths unchanged by this diff.
   - The `PATTERN-heddle-instructions` background (lines 29-31) licenses a reinterpretation for the new path only.

Tool calls: none. Everything I needed was already in the inherited context. I created no throwaway repositories.
