# Research: bench the tuned Weaver against one-card batches

The Weaver tuning change landed without its three measurements.
This adds them as `docs/research/weaver-tuning-bench.md`, with its line in `docs/research/README.md`.
No code changes.

## Result

One run of the `board-viewer-server` plan with the shipped defaults, against the `sonnet[medium]` Weaver run of
`docs/research/weaver-bench-revised.md`:

| Whole implementer row | Before | After |
|---|---|---|
| Batches | 9 | 4 |
| Context at a session's first call, mean | 15.1k | 15.2k |
| Start, skills and plan records, per session | 64k | 51k |
| Source text read again from an earlier batch, estimated tokens | 342k | 141k |
| Test run time inside the batches | 1276 s | 482 s |
| Test run time of the plan-level verify | 243 s | 349 s |
| Dollars | $13.28 | $9.53 |

## Design decisions

- The context of a session's first call does not include the batch prompt, so the report also gives what a session
  holds once its skills and records are in.
- Re-reads are counted by repeated source lines, whatever tool returned them.
  The earlier count, `Read` calls on an already read file, rose from 85k to 146k,
  but `Read` returned 52% of the source text before and 85% after, so it does not compare the two runs.
- Both sides were measured by the same method, which first reproduced the earlier report's row time, dollars,
  code-read total and per-batch test times.

## Limits

One run per side, no review of the result, and a heavier machine load on the after run.
The repository and binary differ in more than the Weaver, so the figures do not isolate any one part of the change.

## Merge danger

**Door:** two-way
**Blast radius:** docs
