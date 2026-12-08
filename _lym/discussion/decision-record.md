## Goal

````markdown
Imported from [issue #415](https://github.com/Knatte18/loomyard/issues/415).

## Seen

`lym loom decision add <beam> --by operator --decision "<text>"` was refused when `<text>` opened with a fenced code block (a line ` ```text `).
The verb writes the entry as `Decision: <text>`, so the opening fence lands mid-line after `Decision: ` and is no fence.
The closing ` ``` ` then sits alone on its line and opens a fence that runs to the end of the file.
The discussion check then reports every later section missing:

```
discussion-section-missing: decision record is missing required section ## Constraints; ... ## Auto-mode assumptions; ... ## Open risks; ... ## Acceptance criteria
```

The error names the sections and says nothing about the fence, so the cause is hard to find.

## Workaround

Start `--decision` with a plain line and a blank line before the fence, such as `"DB's message, as sent:\n\n```text\n...```\n"`.
The fence then starts on its own line and the check passes.

## Expected

`decision add` writes a multi-line `--decision` (or `--rationale`) so that a block construct on its first line stays one, for example by putting the text on the line after `Decision:`.
If it does not, it should refuse with an error that names the unbalanced fence.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - first-line-heading-splits-record (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
