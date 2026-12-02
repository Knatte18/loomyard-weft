# Heddle renders the board-policy skill, so a hub adds its own board rules

The board policy was a plugin skill, `ly:board-policy`, so a rule changed for one hub meant a lym release that changed every hub.
Heddle gains a skill target, and the board policy moves into it as the first such skill.
The shipped layer holds lym's policy, and a repository entry aimed at the target adds or overrides rules for the hub, with no release.

## What changes

- `internal/heddleengine` gains the `board-policy-skill` target.
  It is a file target rendered as `.claude/skills/board-policy/SKILL.md` at each worktree's anchor.
  The file opens with frontmatter whose name and description the target's row fixes, then the heddle marker, then the entries.
  A Claude session started in the worktree lists the skill as `board-policy`, and a Codex session reads the file by path.
- The policy text moves from `plugins/ly/skills/board-policy/SKILL.md` to `internal/heddleengine/board-policy.md`.
  It is embedded as the shipped entry `lym-board-policy`, beside the glossary, through one `markdownEntries` list that replaces `withGlossary`.
  The text gains a note that a rule under "This repository's instructions" is the hub's own and wins where it differs.
- The plugin skill and its `INDEX.md` row are gone.
  Every list that loaded `ly:board-policy` now names `board-policy`: the orch's skills in `agents.yaml`, the board button in `reed.yaml`, and the orch role contract.
- `renderedByHeddle` recognises a file that opens with a frontmatter block and then the marker, so a render still replaces and removes its own skill file and never a hand-written one.
- The Claude session scope turns `board-policy` off in a session that does not preload it, since the file is rendered into every worktree and nothing else hides it.
  The Codex skill loader resolves a skill named without a plugin as a project skill, searching from the anchor up to the nearest `.git` entry.
- `fabric.warp_exclude` in the template lists the skill file, so the warp repository's `info/exclude` covers it.

## Hub config reinterpretations

Three reinterpretations carry existing hub files across the change:

- `agents-board-policy-skill` renames `ly:board-policy` to `board-policy` in `agents.yaml`, matching a whole name only.
- `reed-board-policy-skill` does the same in the hub's `reed.yaml`.
  A worktree's own `reed.yaml` is never rewritten, so each one that still names the old skill is flagged with the way forward.
- `fabric-warp-exclude-template-paths` appends the skill file to a hub's own `fabric.warp_exclude` when its list lacks it.
  A hub that sets no list takes the template's.
  A null list is rewritten as a string, since the encoder would otherwise write the tag out and the strict load refuses it.

## Design decisions

- The skill is a project skill under `.claude/skills`, not a plugin skill, because the hub's rules must be editable per repository.
- Two layers keep lym's policy and the hub's rules apart: the shipped entry changes only with a release, and the repository layer is edited with `lym heddle`.
- `agentconfig.ProjectSkillsDir`, `BoardPolicySkill` and `RetiredBoardPolicySkill` name the folder and both skill names once, for the target table, the scope, the loaders and the rewrites.
- The skill's description in the listing says the hub's own rules follow lym's.

## To check by hand

- This diff delivers the mechanism only.
  The first repository entry, the hub's motif rule, is data in the hub's `heddle.json`, so it lands with `lym heddle set` after this change, not in it.
  Once it is set, check that it is aimed at `board-policy-skill` and that a rendered worktree's `SKILL.md` shows it under "This repository's instructions".
  The rule: propose a motif only when the work is expected to split into three or more tasks, or when its design needs a Discussion with the operator;
  otherwise send it straight to darn, with profile `solid` when it needs more review.
- Check that the override text in `internal/shuttleengine/claudeengine/scope.go` and the `session_scope` comment in `claudeengine/template.yaml` match `resolveSessionScope`.
- Run `lym heddle` against a real hub and open a Claude and a Codex session in a worktree, to see the skill listed and read.
  Tests cover rendering, the Codex loader, the three rewrites and the scope's `board-policy` override, not a live session.

## Merge danger

**Door:** one-way
**Blast radius:** hubconfig
