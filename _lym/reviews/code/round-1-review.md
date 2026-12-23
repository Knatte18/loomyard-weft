---
verdict: APPROVED
findings:
  - id: F1
    severity: NIT
    class: consistency
    origin: handler
    location: internal/rewritecli/cli.go#measuredRate
    summary: The doc comment of measuredRate says it returns the rate the measurements give, but with no measured block that counts it returns the round's default, which the changed comments of divide and MeasuredRate both say.
    fix: "In internal/rewritecli/cli.go, replace the doc comment of `measuredRate` with two lines: `// measuredRate returns the rate the measurements of the worktree anchored at anchor give for the round on choice,` and `// or the round's default when none counts, and where the rate came from.` Change no code."
---

The diff makes the change the record asks for, and no lens found a defect.
The one finding is a comment the change left behind.

### [NIT] The comment of `measuredRate` leaves out the round's default

**Location:** `internal/rewritecli/cli.go`, `measuredRate`

**Issue:** The diff changes this function to take the whole round, so that it can fall back on that round's rate.
Its comment still says only that it returns "the rate the measurements of the worktree anchored at anchor give, and where it came from".
The diff added the fallback to the comment of `divide`, and `MeasuredRate` in `internal/rewriteengine/rate.go` states it too.

## Focus answers

- **The text of `codePoints`.**
  The lead sentence and points 1, 2, 3, 5 and 6 match the record word for word; only line breaks differ.
  Point 4 adds "among the text you are to rewrite in your own files".
  That holds it to the round's scope and the worker's own files, as the record asks.
- **The rendered prompt.**
  Short and long print the points with one blank line on each side.
  Doc prints none, and keeps the single blank line it had before.
  No point conflicts with the rest of the prompt.
  Points 1 and 2 speak of a block that already exists, so they do not stop long from writing a missing docstring.
  Point 5 narrows when a contradiction is reported, and the closing line's `<what differs>` has room for the quoted code.
- **The tests.**
  `TestRewriteFilesDividesAndChecks` still tests the same packing.
  At 2.3 the first two files reach 38,630 tokens and the third would make 57,168, against a target of 45,000.
  At 1.25 all three would fit in 40,200, so the case also fails if short falls back to the old rate.
  The comment's 18,500 holds: 8,060 bytes at 2.3 is 18,538.
  `TestMeasuredRateIsTheHighestOfTheBlocksThatCount` covers the fallback to the rate of the round it is given.
  No test covers which rounds print the points, the rates of long and doc, or the `--help` line.
  None is needed: a break there neither lands wrong code nor loses data, and it has not failed before.
- **The common default.**
  No code, help text or doc file describes one common default any more.
  The long help, the `--rate` flag and `rate_from` agree.
  `--rate` wins, then the highest measured rate on the same model and effort, then the round's default, also under `--model`.
  F1 is the one comment that leaves the default out.

## What was run

- `lym rewrite divide --help`, built from this tree, prints 2.30, 1.25 and 1.25 beside each round's model and target.
- `lym gate test` passed for `internal/rewritecli` and `internal/rewriteengine` in tier0, `internal/rewritecli` in tier1, and `contracts/stencils` in tier0.

## Rejected

- Prompt text in a Go constant breaks PATTERN-stencil-ownership: the record places the points beside the scope in `divide.go`, the template is still read through `stencilstore`, and that entry's own rules provide for prompt text Go fills in.
- The changed target in the integration test is a loosened check: the expected blocks are the same, and the new target still separates the two packings.
- `rate_test.go` passes 1.25 where the short round now has 2.3: the test covers the choice of a rate for a round it builds itself, and the integration test covers short's real rate.
- The change description calls a one-way change two-way: no stored format changes, and a revert restores the old prompt and rate.
