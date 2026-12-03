## Goal

```markdown
## Why

The reports under `docs/research/` carry an outcome line since `research-index-outcomes`, but no common header:
a reader cannot see at a glance when a study ran, on what, by whom, and what became of it.
An outside review on 2026-12-03 cited two reports whose problems had long been fixed, because nothing in them said so.

## Work

1. Define one preamble for every research report in `docs/research/README.md`:
   a fenced `yaml` block right under the title, with
   - `date`: when the study ran;
   - `commit`: the `main` commit it read or ran against;
   - `by`: the run slug, or who wrote it, and the model where an agent wrote it;
   - `status`: one of `open`, `acted-on`, `declined`, `superseded`;
   - `outcome`: what was done because of it, each item with its landing commit or slug;
     for `declined`, why it was declined; for `superseded`, the study that replaced it.
   The outcome line under the title that `research-index-outcomes` added moves into the block; the index line keeps its outcome.
2. Add the preamble to every report the index in `docs/research/README.md` lists.
   Read each date, commit and run from the report itself, its git history and the run records;
   read the outcome from the existing outcome line, the git log and the board.
   A field the sources do not give is written `unknown`, never guessed.
   Change nothing else in a report's text.
3. A darn profile `research` for studies, benches and spikes (operator decision, 2026-12-03):
   it takes the `docs` profile's settings with `report_dir: docs/research` and the writer `opus[medium]`
   (operator: a study's reading of data and its conclusions need opus, not sonnet),
   and its report passage (`reportPassage` in `internal/darnengine/spec.go` and its stencil)
   tells the writer to open the report with the preamble, with `status: open` until something acts on it.
   The `docs` profile drops `report_dir` and stays for documentation changes that write no report.
   The board policy and the hub rules that send an exploration to darn `docs` name `research` instead.
4. A pattern check refuses a report the index lists that has no preamble, a missing field,
   a `status` outside the four, or a `declined` or `superseded` status with no reason or successor.
   It also refuses an index line whose outcome disagrees with its report's `status`.
5. State in `docs/research/README.md` that a landing which acts on a study, or declines or replaces it,
   updates that report's preamble and its index line in the same landing, as it already does for the outcome line.

## Cap

Every report the index lists, once; no study is re-run and no agent is spawned for it.
Reports in a folder's rounds or data files that the index does not list are left as they are.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F13 (class decision, severity MEDIUM, open in rounds 2)
  - hub-rules-still-name-docs-for-explorations (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
