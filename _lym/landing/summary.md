# Settle two old research reports that still stood open

Reports under `docs/research/` with `status: open` hold results that nobody has said yes or no to.
This change closes two of the oldest ones, where no choice is left to make.
It edits their `status` and `outcome`, and the matching outcome lines in `docs/research/README.md`.

- `fixers-on-sonnet-2026-11-03` becomes `acted-on`:
  the hub's `arras.yaml` sets the Plan-Review fixer (`arras.plan.fixer_model`) to `sonnet[medium]`,
  as the report recommended (Bolt commit `0f8402f045d`).
  The shipped template still resolves to `opus[medium]`, and the Discussion fixer stays on Opus, also as recommended.
- `test-targets-bench-2026-11-07` becomes `declined`:
  it proposed nothing to build, and its 48 s expectation lost its subject
  when the narrow `internal/fabricengine` tests were replaced with broad flow tests (`42172d7c2`).
  The count from an unnarrowed test pass, which would confirm that no unit test is lost, was never taken;
  the report's static check, which found no unit test lost, stands.
  The new `outcome` line in the report says "found no test lost", which is wider than that check: it covered unit tests only.

## Merge danger

**Door:** two-way
**Blast radius:** docs
