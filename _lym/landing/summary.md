# Measure the local run of farm-skipped tests on two landing gates

`985e88b31` starts the tests a farm is expected to skip on the hub's machine beside the farm run, and selects a skipped subtest alone.
It landed without figures from a real farm call.
This change adds them as a report, `docs/research/farm-skips-run-b-followup-0332a0.md`, and lists it in the research index.
No code changes.

The report reads the first two landing gates that ran with that version installed, both on Septim,
against the 33 passing landing gates of 2026-12-23 before it:

- **Overlap.** In the second gate the local tests started 3 s after the farm run and 84 s before it ended.
  The first gate had no list of skipped tests yet, so its local tests ran after the farm part, as designed.
- **Tests started locally.** 48 in each gate, against 154 before.
- **Test binaries.** Still 6, since a binary is counted per package.
- **Time from the end of the farm part to the next tier.** 14 s and 1 s, against a median of 51 s before.

No fault was found.

## Design decisions

- The figures come from `lym gate report` over landing gates that had already run; no gate was run for the study.
- The report claims no change in the farm part's own length, which varies between calls for other reasons.
- `lym gate report` gives no duration for the local run, so the report bounds it from the start of the next tier and says so.

## Merge danger

**Door:** two-way
**Blast radius:** docs
