---
round: 1
focus:
  - "`codePoints` in `internal/rewriteengine/divide.go` against the record's `## The text`: compare the lead sentence and all six points word by word, and settle whether the reworded point 4 limits it to the round's own scope and the worker's own files as the record asks."
  - "The rendered worker prompt per round: does `rewrite-template-worker.md` with `stencil.FillOptional` give short and long the points and doc none, with sound spacing in both cases, and does any point conflict with the scope or other instructions of a round that receives it, long's writing of missing docstrings included?"
  - "Do the tests check what this change adds, namely which rounds print the points, each round's default rate, the fallback in `MeasuredRate` and the `--help` line? Check too whether the changed target and comment in `TestRewriteFilesDividesAndChecks` still test the same packing, and whether the comment's token figure holds."
  - "The replacement of `DefaultRate` by `Round.Rate`: does any code, help text, doc file or comment still describe one common default, and do the texts on where a rate comes from agree with each other, including with `--model` or `--rate` given?"
---
The diff is one commit over seven files.
The entries cover the two changes the record asks for: the worker points and the per-round default rate.
