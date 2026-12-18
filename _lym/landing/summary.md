# A bench never waits for a quiet machine

A bench entry capped its calls to run only while the machine held at most two other runs.
On a busy machine that condition never held, so the run stood still, and other runs have stalled the same way.

`internal/heddleengine/board-policy.md` gains one rule in its "Benches and measurements" section:
a bench, trial or measurement never waits for a quiet machine, a load threshold or a count of other runs.
Its calls run at once, and its report states the load during each call, such as the other runs going and the load average.

## Design decisions

- The rule asks the report to record the load rather than to control for it,
  so figures taken on a busy machine can still be read with their context.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
