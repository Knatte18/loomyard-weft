## Goal

```markdown
## Operator view (2026-12-02)

Repository-specific instructions such as board policy belong in heddle, so everything of that kind is kept in one place.
A skill can be rendered from heddle entries like any other target.

## Seen (2026-12-02)

`ly:board-policy` is a plugin skill, `plugins/ly/skills/board-policy/SKILL.md`, shipped to every hub with the plugin.
Changing a rule in it for one repository means a landing on lym's `main` and a deploy,
and the rule then holds for every hub.
The operator wanted a rule only this hub needs: propose a motif only when the work is expected to split into three or more tasks,
or when its design is open enough to need a Discussion with the operator;
otherwise send it straight to darn, with profile `solid` when it needs more review.
A motif costs about 26 USD for Discussion alone, against about 10 USD for a darn `light` run (`lym report cost`, 2026-11-25 to 2026-12-02).

## Idea

- Heddle gains a skill target: a skill whose text heddle renders from its layers, the shipped layer holding lym's general policy
  and the repository layer adding or overriding rules for the hub.
- `ly:board-policy` moves into heddle as the first such skill, so a hub changes its board policy with `lym heddle` and no release.
- The motif rule above is the first repository entry.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 2)
  - motif-rule-not-landed (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
