# Sharpen the rewrite worker prompt and set a default rate per round

The `short` and `long` workers of `lym rewrite` now get six points on how to rewrite comments and docstrings,
and each round sizes unmeasured blocks by its own default rate.
Trial runs of the `short` round on `haiku[medium]` showed rewrites that lost facts,
described mechanisms or only rewrapped text.

## Changes

- Each `Round` in `internal/rewriteengine/divide.go` carries its own `points`,
  which `rewrite-template-worker.md` prints when they are not empty.
  `short` and `long` share one text; `doc` gets none, since the points speak of code and nothing was tried on doc files.
- Point 4, to give functions of the same kind docstrings of the same form,
  is limited to the text the worker is to rewrite in its own files.
- `Round.Rate` replaces the `DefaultRate` constant, and `MeasuredRate` takes a `Round` instead of its name.
  `short` defaults to 2.3 context tokens per byte, so its unmeasured blocks hold fewer files;
  `long` and `doc` keep 1.25, since nothing was measured there.
  The trial runs with the points used about 2.2 and 2.3 tokens per byte.
  A measured rate or `--rate` still takes precedence.
- `lym rewrite divide --help` lists each round's default rate beside its model and target.

## To check by hand

The prompt as it stands has not been tried on a model.
The trial runs covered only the `short` round and an earlier form of the first five points;
the sixth, on keeping a fact when cutting a sentence that breaks a rule, is untried.
Read the diff of the first real rewrite for lost facts.

## Merge danger

**Door:** two-way
**Blast radius:** rewrite
