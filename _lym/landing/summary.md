# State the threat model on one page

`docs/security.md` now says what lym defends against, what it does not, and which risks are accepted or open.
The parts existed in package docs and `pattern/` files, but no page joined them,
so a designer or reviewer had no one answer to how cautious to be.
The need is greater since the tent around sessions was removed (`60beb0e38`).

- The page links to the rules and code that hold each defence and restates none of them.
- `PATTERN-network-module` in `PATTERN.md` links to the page.
- `docs/research/cherny-workflow-study.md`, which proposed the page, is marked as acted on, with what became of each of its five items.
  Its index entry follows.

## Design decisions

- One risk stands as accepted: agents and what they build run with the user's own rights, for now.
  Its source is the operator's design in the board project `goal-driven-projects`.
- Every other risk stands as open, also where a package doc or an arbiter's or a parent's ruling calls it accepted,
  since none of those records the operator's own word.
- The user note `accept-open-security-risks` asks the operator to accept or refuse each open risk.
- The page names no machine, address or account.

## To check by hand

- That the open risks are worded as the operator wants them to be read in a public repository.

## Merge danger

**Door:** two-way
**Blast radius:** docs
