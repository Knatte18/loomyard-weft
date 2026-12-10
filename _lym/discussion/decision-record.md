## Goal

```markdown
## What was seen

The orch's system prompt is assembled from the shipped orch role under `contracts/orchrole/`, the shipped glossary,
and every heddle entry aimed at the `orch-prompt` target (`internal/orchengine/prompt.go`).
The operator can read the heddle entries in Bolt's `HEDDLE.md`,
but no file shows the whole prompt an orch session gets, and finding the role means hunting for `orch-role.md` in lym's source.

## The change (operator, 2026-12-09)

- lym renders the orch's whole system prompt, as an orch session of the hub would get it, into one file in the Bolt checkout,
  beside `HEDDLE.md`, such as `ORCH.md`.
- It holds the role, the glossary and every `orch-prompt` heddle entry, in the order the orch gets them,
  with a heading naming the source of each part,
  and a list of the side files (`role-*.md`) the role points to, each with the event that makes the orch read it.
- lym renders it again whenever one of its sources changes: at every heddle render, and when a new lym is installed.
  Bolt's sync commits it as it commits `HEDDLE.md`.
- The file is for reading only; a header says how each part is changed:
  `lym heddle set` for heddle entries, a task on lym for the role.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - orch-md-omits-claude-and-agents-prompt-entries (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-92f595 -->
- Ruled by arbiter on 2026-12-10, on finding F1, at round 1 at Code-Bouncer of run orch-prompt-in-bolt: Option (a): keep ORCH.md as built. The board entry defines the orch's system prompt as the role, the glossary and the orch-prompt entries, and the file shows all three. The intro's pointer to HEDDLE.md for the claude-prompt and agents-prompt entries stays.
<!-- /lym:ruling arbiter-r1-92f595 -->

<!-- lym:ruling arbiter-r2-e28fdb -->
- Ruled by arbiter on 2026-12-10, on finding F1, at round 2 at Code-Bouncer of run orch-prompt-in-bolt: Option (a): keep ORCH.md and orchPromptText as built. The board entry says the file holds the role, the glossary and the orch-prompt entries, and the intro's pointer to HEDDLE.md for the claude-prompt and agents-prompt entries stays.
<!-- /lym:ruling arbiter-r2-e28fdb -->
