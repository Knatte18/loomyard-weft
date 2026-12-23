# Sharpen the rewrite worker prompt for the code rounds

`rewrite-worker-points` · Task · enhancement, stencil · running · Code-Burler-Review

## What was seen

The rewrite pilot (`rewrite-trial`) ran the short round on `haiku[medium]`, one run each, judged by reading the diffs:

- `internal/termwindow` with today's worker prompt gave four faults:
  a docstring skipped over a contradiction that is none, one that still told the mechanism, one only rewrapped, one that lost a fact.
- The same package with points 1 to 5 below as focus: all four gone, two smaller new ones,
  a lost fact and a file header that says almost nothing.
- `internal/friction`, which the points were not written from, with the same points: 37 blocks changed, two lost facts, no false claim.
- Point 6 is written against the lost facts and is not tried yet.

The blocks also used about 2.2 and 2.3 context tokens per byte with the points, against the default of 1.25,
so the first blocks of a rewrite, which no measurement sizes, come out too large.

The operator wants the prompt sharpened for every rewrite, before the whole repository is rewritten.

## The change

- Each round carries its own points for the worker prompt, beside its scope in `internal/rewriteengine/divide.go`,
  and `contracts/stencils/rewrite/rewrite-template-worker.md` prints them.
- The two code rounds, short and long, get the text below.
  The doc round gets none: the text speaks of code, and nothing was tried there.
- Each round carries its own default rate.
  Short gets the highest rate the pilot measured with the points, about 2.3, reckoned as `MeasuredRate` reckons it.
  Long and doc keep 1.25, since nothing was measured there.
- `lym rewrite divide --help` prints each round's default rate beside its model and target.

## The text

Cut text that says how the code works, who calls it, how it can fail or what other packages do.

1. Before you edit a block, name the rule it breaks. If it breaks none, leave it exactly as it is: never only rewrap it or swap words.
2. After you rewrite a block, compare it with the old text word by word. Each word that is gone was a broken rule or a repeat, never a fact, such as "new" in "a new window".
3. Say what a function gives its caller, never the mechanism, such as polls, loops or helpers.
4. Functions of the same kind get docstrings of the same form. When you change one, change the others too.
5. Report a contradiction only when the code in the file itself shows it, and quote the line that does. A doubt about an outside program is no contradiction: rewrite the block as usual.
6. When a sentence breaks a rule but holds a fact the reader needs, keep the fact in words that break none, such as "A failure is only logged" or "for WSL".

Point 4 holds within the round's own scope and the worker's own files.
