Fixed `contracts/stencils.TestJobTexts_NoNewRepeatedLine`:
removed the `autonomy-answerer + beam-template-piecer` entry from `repeatedLineList`,
since the change to the answerer prompt's verdict line left the two texts with no shared line.
Committed as a `fix:` commit.

`lym gate test ./contracts/stencils` and `lym gate test --gate darn-write` both pass.
No failure left.
