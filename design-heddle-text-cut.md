# Cut lym's shipped heddle texts by the prose cut test

`heddle-text-cut` · Task · enhancement, heddle, orch

Depends on: [`heddle-shared-operator-layer`](design-heddle-shared-operator-layer.md), [`orch-skill-load-after-compact`](design-orch-skill-load-after-compact.md)

## What was seen

The text lym ships into agent prompts through heddle is long and padded.
It was written without `scribe:prose` loaded, and its cut test was never applied.

## Decision (operator, 2026-12-10)

Rewrite every text lym ships through heddle by `scribe:prose`'s cut test:
a sentence that can be removed without changing the meaning is removed.
Each rule is one short line, with no background, examples or restating.
A rule another shipped text already states is kept in one place only.
Meaning stays as it is: no rule is added, dropped or changed in what it requires.

Scope: the shipped heddle texts and the role texts they render.
Find them from `internal/heddleengine/shipped.json` and `contracts/orchrole/`, and include `internal/heddleengine/board-policy.md`.
Update the tests that pin their wording.
