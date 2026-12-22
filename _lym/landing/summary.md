# Bench Sonnet 5.6 against Sonnet 5.5 as writer and reviewer

Adds a study of `claude-sonnet-5-6` against `claude-sonnet-5-5`, in `docs/research/model-bench-sonnet-5-6.md`.
Its data lies in the folder of the same name, and the research index lists it.
No code changes.

Both models wrote one landed change, `spawn-fits-window`, from its base commit, and both reviewed it with the `review-code` fan.
All sessions ran at `medium`, and blind judges compared the results.
Every figure rests on one session per model and round.

- **Speed:** Sonnet 5.6 wrote the change in 303 s against 366 s, and reviewed in 165 s against 213 s.
  It wrote 175 output tokens a second against 133 as writer, and 174 against 165 as reviewer.
- **Quality:** the judges preferred Sonnet 5.6 in both rounds.
  Its review found a session that cannot fit even an empty account, which the Sonnet 5.5 review missed.
- **Fan-out:** both models started three forks together, waited for all of them and used them all.
- **Cost:** equal as writer, at about $1.26, and higher for Sonnet 5.6 as reviewer, $1.22 against $0.93.

The study recommends Sonnet 5.6 for the darn writer and the Code-Review reviewer.
It recommends it for the implementer and fixer too, but only by inference, since neither role was run.

## Design decisions

- Costs are given at two cache-write prices, because the sessions wrote the 5-minute cache and not the 1-hour one.
- The follow-ups stand in the report alone, and no separate notes were filed for them.
- Both written changes are kept as diffs against `0312ee037`, so their tests can run later.

## Not run

- Neither stored diff has been tested.
  Both add lines to two files that already stood at their length limit, so the file-length check should fail on each.
- `cmd/lym/researchpreamble_test.go`, which checks the report's preamble and index entry, was not run on this change.

## Merge danger

**Door:** two-way
**Blast radius:** docs
