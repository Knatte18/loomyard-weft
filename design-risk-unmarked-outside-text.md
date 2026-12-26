# Treat text from outside as data in every agent that reads it

`risk-unmarked-outside-text` · Task · enhancement, landing, stencil · running · Code-Burler-Review

Depends on: [`accepted-risks-on-page`](design-accepted-risks-on-page.md)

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
