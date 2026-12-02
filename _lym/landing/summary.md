# Heddle renders the board-policy skill, with a hub's rules after lym's

The board policy was the `ly:board-policy` plugin skill, shipped to every hub with the plugin.
Changing one rule for one repository meant a landing on `main` and a deploy, after which the rule held for every hub.
This change moves the policy into heddle, which already keeps a hub's instructions in one place,
so a hub adds or tunes board rules with `lym heddle set` and no release.

## What changes

- **Skill targets in heddle.**
  A target row may name a skill: heddle then renders the target as that skill's `SKILL.md` under the anchor's `.claude/skills/<name>/`.
  The file opens with the skill's frontmatter (name and description, fixed by the row), then the heddle marker,
  then lym's shipped entries and the repository's entries under the usual two headings.
  A later render recognises its own file by the marker behind the frontmatter, and leaves an unmarked `SKILL.md` alone with a warning, as for every file target.
- **`board-policy-skill`, the first skill target.**
  It renders `.claude/skills/board-policy/SKILL.md`.
  Its shipped entry `lym-board-policy` is embedded from `internal/heddleengine/board-policy.md`, the former plugin skill's text,
  in the same way the glossary is embedded from `glossary.md`.
  The text now says that a rule under "This repository's instructions" is the hub's own and wins where it differs.
  A hub that sets `heddle.lym_override` can also replace the shipped policy's text through `lym heddle set lym-board-policy --layer lym`.
- **Sessions load `board-policy`.**
  The orch's skill list in the agents template and the prime's `board` shortcut in both reed templates load `board-policy` in place of `ly:board-policy`.
  Claude Code lists a project skill under `.claude/skills` by its bare name.
  Codex's skill loader now resolves a skill named with no plugin from `<anchor>/.claude/skills/<name>/SKILL.md`,
  in the load line, the load check and the launch manifest, so both engines load the same file.
- **The plugin skill is removed** from `plugins/ly/skills`, with its index row.
- **Exclude list.** The skill's file joins `fabric.warp_exclude` in fabric's template, so it is never tracked.

## Design decisions

- One shipped entry holds the whole policy, rather than one entry per section.
  A hub adds rules as repository entries, which render after lym's;
  replacing lym's text outright goes through the existing override layer.
- The skill keeps its name and description in the target table, in code, so a rendered file is always a valid skill whatever entries the hub holds.
- The skill name lives once, as `agentconfig.BoardPolicySkill`, which heddle's target row and the reinterpretation both use.
- Three config reinterpretations carry existing hubs across:
  `agents-board-policy-skill` and `reed-board-policy-skill` rename `ly:board-policy` to `board-policy` in a hub's `agents.yaml` and `reed.yaml`,
  and `fabric-warp-exclude-template-paths` appends to a hub's own `fabric.warp_exclude` each template path it lacks,
  without which the skill's file would stay unwritten in that hub.
  A hub that sets none of these keys takes the new template values and is left unchanged.
- The first repository rule, on when to propose a motif, is hub data in the Bolt checkout's `heddle.json`, not code.
  It can only be set once a binary holding the `board-policy-skill` target is deployed, since `lym heddle set` refuses an unknown target.
  After the deploy, it is set with:

  ```
  lym heddle set motif-threshold --order 10 --targets board-policy-skill --text-file rule.md
  ```

  with `rule.md` holding:

  ```markdown
  ## When to propose a motif

  - Propose a `motif` task only when the work is expected to split into three or more tasks,
    or when its design is open enough to need a Discussion with the operator.
  - Otherwise send the work straight to darn, with profile `solid` when it needs more review.
  ```

## Tests

- `TestRender` gains a case for the skill target: the frontmatter, marker, shipped policy and hub rule in order;
  a re-render over its own file with no warning; and an unmarked `SKILL.md` left alone and reported unwritten.
  The written-file lists in `TestRender` and the integration render test now include the skill's file.
- `TestSkillPath` (Codex) gains rows for a project skill found under the anchor and an absent plugin skill of the old name.
- `TestRenameBoardPolicySkill` and `TestAddTemplateWarpExcludePaths` pin the reinterpretations' rewrites and their unchanged cases.
- The reed template test and the heddle CLI's `file_targets` listing carry the new skill name and target.

## Merge danger

**Door:** one-way
**Blast radius:** heddle
