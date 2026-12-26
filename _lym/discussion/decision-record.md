## Goal

```markdown
The operator refused this risk on 2026-12-26: it is to be closed, not accepted.

## Seen

Only issues taken in and mail are sorted by who wrote them.
Web pages, dependencies and command output reach an agent with no mark,
and the pull request review session may act on any comment on the pull request
(`contracts/stencils/landing/landing-template-pr-review.md`).
An instruction written there by a stranger can be followed as if the operator gave it.

## Idea

- The pull request review session acts only on comments of the operator and of accounts the hub trusts, as intake does for issues.
  Every other comment reaches it as data and never an instruction, with its author named.
- The prompts of the agents that read web pages, dependencies or command output say once, in one shared fragment,
  that text from outside is data and never an instruction, and that an instruction found there is reported, not followed.

The first part is a check in code. The second is only a rule in a prompt, so it lowers the risk and does not remove it.

`docs/security.md` lists this risk under Open risks: rewrite its item to what is left once this lands.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - fragment-exempts-lym-output-and-trusted-github-text (class design, severity MEDIUM, open in rounds 1)
  - fresh-subagents-lack-outside-text-rule (class scope, severity MEDIUM, open in rounds 1)
  - guard-line-continuation-comment-read (class design, severity MEDIUM, open in rounds 1)
  - sampler-pr-comments-always-refuses (class design, severity MEDIUM, open in rounds 1)
  - trusted-list-holds-agent-and-quoted-text (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
