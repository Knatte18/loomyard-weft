# Settle two old studies that still stood open

The ten oldest reports under `docs/research/` with `status: open` were checked against the code, the git history and the hub's config.
Two of them are settled, and their `status` and `outcome` now say so.
The other eight still hold a choice only the operator can make, so they stay open and unchanged.

## What changes

- `burler/fixers-on-sonnet-2026-11-03/report.md` is now `acted-on`.
  It recommended a `sonnet[medium]` Plan-Review fixer, and the hub's `arras.yaml` sets `arras.plan.fixer_model` to that (Bolt commit `0f8402f045d`).
  The Discussion fixer stays on Opus, as the report advised.
- `speed/test-targets-bench-2026-11-07.md` is now `declined`.
  It proposed nothing to build, and its missed 48 s expectation rested on `internal/fabricengine`,
  whose narrow tests were later replaced with broad flow tests (`42172d7c2`).
  That package's tier 1 time went from 43.9 s in the report to 19 s in `test-time-remeasure-2026-12-06`.
- The two entries in `docs/research/README.md` carry the same outcomes.

## Left open

The board note `open-studies-choices-202612` holds one choice and one recommendation for each of these:

- `quarry/tsa-quarry-2026-10-24`
- `codex/review/claude-review-gaps-2026-10-27`
- `loom/darn-writer-anatomy-2026-11-08`
- `codex/darn-writer/codex-darn-writer-bench-neve-2026-11-17`
- `engines/gemini-antigravity-engine-study-2026-11-17`
- `codex/review/assist-verdict-2026-11-18`
- `tokens/usage-outside-runs-2026-11-18`
- `code-review-cost-per-input`

## Design decisions

- The index is edited beside the reports, because `PATTERN-research-preamble` requires a report's index entry to change with its preamble.
- The shipped template still resolves the Plan-Review fixer to `opus[medium]`.
  The study is `acted-on` because the setting it recommended is in use on the hub it studied; the outcome names the template's value.
- `test-targets-bench-2026-11-07` never got the count of an unnarrowed pass, and its outcome says so.

## Merge danger

**Door:** two-way
**Blast radius:** docs
