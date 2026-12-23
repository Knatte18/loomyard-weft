- `lym gate test --gate card` answered with a fixer's reply: the fixer had committed `aed277099` on the branch,
  with the subject `fix: rewrap the role comments and fold the start-before-join case into the strand flow`,
  not the card's subject with ` (fix)`.
- `internal/shuttleengine/claudeengine/testdata/settings-golden.json` holds the guard rows' patterns, and no Go file names it.
  It is about 1.4 MB with lines of 84 thousand characters, so keeping it in step with a row change took hand edits of the escaped patterns.
