# Sharpen the rewrite worker prompt for the code rounds

`lym rewrite divide` now gives the workers of the `short` and `long` rounds six points beside the rules of their skills.
A trial of the short round on Haiku showed what the old prompt let through:
blocks that were only rewrapped, docstrings that still told the mechanism, lost facts,
and a docstring skipped over a contradiction that was none.
The points name each of these.

Each round also carries its own default context rate, used until a block of the round is measured.
`short` goes from 1.25 to 2.3 tokens per byte, about the highest rate the trial measured with points in the prompt,
because blocks sized at 1.25 came out too large.
`long` and `doc` keep 1.25, since nothing was measured there.
`lym rewrite divide --help` prints each round's rate beside its model and target.

Design decisions:

- The points stand beside each round's scope in `internal/rewriteengine/divide.go`,
  and `rewrite-template-worker` prints them only when the round has any.
  The `doc` round has none: the points speak of code, and none were tried on doc files.
- Point 4, which asks for one docstring form for functions of the same kind,
  is limited to the text the round rewrites in the worker's own files.
- `MeasuredRate` takes the round instead of its name, and falls back on that round's rate.
  The exported `DefaultRate` is gone.
- A round's default rate also holds when `--model` names another model than the round's own.

Not tried: point 6, on keeping a fact when its sentence breaks a rule, was written after the trial,
and no `long` round has run with the points.

## Merge danger

**Door:** two-way
**Blast radius:** rewrite
