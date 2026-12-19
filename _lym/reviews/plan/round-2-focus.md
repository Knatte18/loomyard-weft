---
round: 2
focus:
  - "Cards 2-10 (`_lym/plan/02-reset-rules.md` through `10-cli-outcome-rules.md`), rule moves: read each engine and CLI function a card edits and settle whether the described facts and steps keep today's reads, their order, their error handling and the refusal words, including branches the card's account does not mention."
  - "Cards 2-10, table rows: compare each card's list of rows and its 'holds the rules of' claims against the tests it names, and settle whether any branch or critical case those tests prove is left with neither a row nor a flow step, especially wiring a hand-built row cannot reach."
  - "Cards 15 and 21 (`_lym/plan/15-engine-cut.md`, `_lym/plan/21-cli-cut.md`): read each test file of internal/websterengine and internal/webstercli and settle whether every rule a deletable test proves has a named core row (cards 1-10) or flow step (cards 12-14 and 17-20). Include comments elsewhere in the repository that name a deleted test or fixture as their proof."
  - "Cards 11-22, engine fixtures: for each fixture builder and fake in internal/websterengine, settle which card removes, keeps or moves it, and whether a keep-list in card 15 or card 21 contradicts another card's claim."
  - "Cards 16-20, the CLI rig and flows: for each step, settle which setup it needs (environment variables, HOME and state directories, installed tools, extra branches, config the rig's base must carry) and whether the rig or the card names it, which steps touch process-global state and so cannot be parallel, and in what order wiring and environment changes must happen."
---

Function fidelity, row lists and most test files of both packages have had no fresh read.
The flow cards need their setup and process-global state settled after the fixes.
