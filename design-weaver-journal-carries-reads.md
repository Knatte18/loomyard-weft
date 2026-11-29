# A Weaver batch passes on what it found in the code, so the next one reads less again

`weaver-journal-carries-reads` · Note · enhancement, weaver, stencil

## Seen

The bench `docs/research/weaver-bench-revised.md` measured file reads that hit a file an earlier batch had already read:
336k to 381k tokens in the Haiku runs and 85k in the `sonnet[medium]` run, over nine one-card batches.
The run journal carries only what earlier batches struggled with and what later ones must keep in mind.

## Idea

A batch's report adds to the journal the files and spans it found its cards needed, with one line on what each holds.
The next batch reads those spans directly instead of searching and reading whole files again.
Measure re-read tokens before and after on one bench run.
