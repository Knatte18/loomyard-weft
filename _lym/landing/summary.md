# Have a review fix check where a moved file may lie

A review finding's proposed fix put the file that stands in for a login file under the per-user temp root.
tenter refuses that place, since the agent policy grants the root and tenter refuses a start whose grants reach a login file.
The fixer found the refusal only by reading tenter's protected-file check.

The review-file format (`contracts/stencils/burler/burler-review-format.md`) lists the facts a reviewer reads in the code before writing a `fix`.
It now adds one more: for a fix that puts a file or directory in a new place,
every check that refuses a place for it and the `PATTERN` entry that places it.
The bullet gives the login-file rule as its example.
Fixers read the same format, so the rule reaches both halves of a review round.

Closes #509

## Design decisions

- The rule is stated as a fact the reviewer checks before proposing a placement, not as a tenter section of its own,
  so it covers any check that refuses a place for a file, not the login file alone.
- The change is stencil prose only, so no test pins it: a test of a stencil's static wording would pin text, not behaviour.
  The login-file placement itself stays enforced in `internal/tenting`'s `emptyLoginFile`.

## Merge danger

**Door:** two-way
**Blast radius:** burler
