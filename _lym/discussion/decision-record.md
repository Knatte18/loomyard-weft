## Goal

```markdown
## What was seen

The second pilot of the comment rewrite, `rewrite-pilot-2`, ran on 2026-12-24 over four packages.

- `lym rewrite check` passed 7 files that gofmt then had to repair, 6 from Haiku and 1 from Sonnet.
  Two had an edited code line, such as `seed :=func(`, one had a comment that lost its indentation,
  and four had struct fields out of line after a comment was removed.
- `CommentsOnly` in `internal/rewriteengine/comments.go` compares the tokens of a Go file, so a change of layout alone passes.
- The leads were 62 % of the pilot's cost, $6.93 of $11.18.
  Each lead writes the whole prompt of every worker and reviewer out again, and reads it back at each later step.

- In `rewrite-part-1` the coordinator's own context passed 320,000 tokens after 18 minutes, before the `long` round had begun.
  It read the leads' reports and the source, checked the readers' findings and made the corrections itself.

## Workaround used

The pilot's coordinator ran gofmt on the changed files before the commit.

## Expected

- No file with broken layout is committed by a rewrite, and no lead or worker has to remember a step for it.
  Removing a comment may change the alignment beside it, so a layout change that the language's formatter makes is right.
- The same holds for the other languages `readerOf` reads, as far as the hub has a formatter for them.
- A lead starts a worker or reviewer with a short prompt that names where the full one stands.
  `check` still finds the agent by its opening line, and still fails a block whose agent did not read its full prompt.
- The coordinator only organises (operator, 2026-12-24): the spec has it hand each finished area to a fresh subagent,
  which checks the area, corrects it and answers in a few lines, with the details in a file.
  The coordinator starts leads and checkers and commits; it reads source only for a point a checker could not settle.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - checker-commits-area-with-changed-code (class design, severity MEDIUM, open in rounds 1)
  - rewrite-report-and-details-names-clash (class design, severity MEDIUM, open in rounds 1)
  - rust-trailing-comma-layout-restored (class design, severity MEDIUM, open in rounds 1)
  - rustfmt-rewrites-child-modules (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
