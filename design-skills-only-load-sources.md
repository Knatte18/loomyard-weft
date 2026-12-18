# Content a skill and a stencil both need lives in one shared file, which each loads

`skills-only-load-sources` · Task · enhancement, heddle, docs

Depends on: [`peer-service-pairing`](design-peer-service-pairing.md), [`stencil-shared-run-calls`](design-stencil-shared-run-calls.md)

## Seen

The operator finds the board-policy skill far too long, and dislikes a skill being the source of anything (2026-12-16).
Today board-policy is rendered from `internal/heddleengine/board-policy.md` and holds the rules themselves, and ly:board holds the board verbs documentation.
Stencils often need what a skill holds, and today they cannot read it from one place.

## Idea

Content that more than one kind of reader needs, such as a skill and a stencil, lives in one shared shipped file or in code;
each skill and stencil that needs it loads or points at that file, and never holds its own copy.
A skill whose content only that skill's readers need may keep it.
Split board-policy into short shipped files by topic, each loaded only where needed, and cut what lym already enforces in code.

Operator decision (2026-12-17): no universal rule that a skill is never a source;
the rule is that content a stencil or another reader also needs moves to a shared place.


## The board texts from the instruction study

The report `docs/research/one-instruction-per-job.md` gives jobs 18, 19 and 22, the board texts, to this task:
state each once, as its shared texts give them.
