# Skills only load shipped rule files; no skill is the source of a rule

`skills-only-load-sources` · Task · enhancement, heddle, docs

Depends on: [`one-instruction-per-job`](design-one-instruction-per-job.md), [`entry-type-rule-set`](design-entry-type-rule-set.md), [`sandbox-verb-broker`](design-sandbox-verb-broker.md), [`lymnet-module-base`](design-lymnet-module-base.md), [`peer-start-root-steps`](design-peer-start-root-steps.md), [`peer-service-pairing`](design-peer-service-pairing.md)

## Seen

The operator finds the board-policy skill far too long, and dislikes a skill being the source of anything (2026-12-16).
Today board-policy is rendered from `internal/heddleengine/board-policy.md` and holds the rules themselves, and ly:board holds the board verbs documentation.

## Idea

Every rule lives in a shipped file or in code. A skill is only a thin wrapper that loads such a file into an agent that needs it.
Split board-policy into short shipped files by topic, each loaded only where needed, and cut what lym already enforces in code.