# Read a list in an answerer verdict as one string

A relay answerer can write a YAML list where its verdict takes one string.
The verdict then failed to parse with `cannot unmarshal !!seq into string`,
and the question was handed on without the answerer's reason.

The fix works on both sides:

- The `autonomy-answerer` stencil now says each value is one string and never a list.
- `internal/relayengine` reads a list under any verdict key as one string, its items joined by `; `.

An unquoted list item holding `: ` parses as a mapping, so an item that is not a scalar is rendered as its YAML text.
An alias item reads as the value it refers to, and no test covers that case.

The `repeatedLineList` entry for `autonomy-answerer + beam-template-piecer` is removed,
because the edited stencil line was the one the two shared.

To check by hand:

- In `joinSequence` (`internal/relayengine/answerer.go`), confirm that a list with a mapping-shaped item is joined
  and no longer fails to parse.
  `TestRelay_AnswersAQuestionAtEveryLevel` has such an item under `reason`.

## Merge danger

**Door:** two-way
**Blast radius:** relayengine
