---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Card 19 now sets the standalone and wrongly-entered-hub steps' environment as the two cli_integration_test.go tests do, and runs neither those steps nor TestWiringFlow in parallel."
  - id: F2
    status: resolved
    answer: "Card 16 adds the backend-anchored template and rig, card 19 adds the subpath step, and card 21 names it in the pathRules comment. A hub-mode wire needs no seeded config, as TestWire_HubModeStaleStampReconcilesTheHubBase wires an unseeded hub copy."
  - id: F3
    status: resolved
    answer: "Cards 15 and 21 read their package's tier0 git_calls before committing, and card 22 only states the figure."
  - id: F4
    status: resolved
    answer: "Card 18's host-run setup follows newHostResetFixture and TestResetForTent_MovesOnlyTheOwnBranch, inside its own t.Run."
  - id: F5
    status: resolved
    answer: "Card 15 lists cmd/lym#fileLengthRatchet and says when to lower or remove an entry."
  - id: F6
    status: resolved
    answer: "Card 18 wires the websterCLI before it sets the two tent variables, the order hostreset_test.go uses."
  - id: F7
    status: resolved
    answer: "Card 20 settles both refusal cases. yamlengine.SetValues replaces a template sequence from a flow list, and gateslot.LoadConfig over a directory with no board and no gate.yaml names lym config gate."
  - id: F8
    status: resolved
    answer: "The two wrongly named tests are gone from card 15 step 3."
  - id: F9
    status: resolved
    answer: "Card 21 lists the study and its index and extends both outcome lines."
  - id: F10
    status: resolved
    answer: "The seedGitRepositoryRoot example is gone from card 21 step 4."
  - id: F11
    status: resolved
    answer: "cliRig.run executes through clihelp.ExecuteIn at the anchor directory."
  - id: F12
    status: resolved
    answer: "Card 10's facts carry no batcher field, and both batcher checks stay in scopedValidate, as validate.go holds them."
  - id: F13
    status: resolved
    answer: "Settled by the added entry 'Added after Discussion (parent, 2026-12-19): Plan review's undriven focus entries are accepted'."
---

# Plan review, round 2

The thirteen prior findings are resolved.
No changed hunk holds a BLOCKING defect.
The code read covers what the changed hunks and the prior findings rest on.
No tests were run: the target is a plan, and each claim checked here is settled by the source it names.

## Rejected

- Card 20's undeclared-tier bullet names only `gates.webster.tiers` as set.
  A hub that declares no tier gets the key with no refusal (`internal/gateslot/tiers.go`, `Config.Gate`), so the case needs a declared `tier0` too.
  The bullet above it has each case's gate set as a whole tier, which covers this.

## Focus departures

- "Cards 2-10 (`_lym/plan/02-reset-rules.md` through `10-cli-outcome-rules.md`), rule moves: read each engine and CLI function a card edits and settle whether the described facts and steps keep today's reads, their order, their error handling and the refusal words, including branches the card's account does not mention."
  Not driven beyond card 10's changed validate-scope hunk.
  The added entry "Plan review's undriven focus entries are accepted" accepts this gap, and an incremental round raises new findings on changed hunks alone.
- "Cards 2-10, table rows: compare each card's list of rows and its 'holds the rules of' claims against the tests it names, and settle whether any branch or critical case those tests prove is left with neither a row nor a flow step, especially wiring a hand-built row cannot reach."
  Not driven, for the same reason.
- "Cards 15 and 21 (`_lym/plan/15-engine-cut.md`, `_lym/plan/21-cli-cut.md`): read each test file of internal/websterengine and internal/webstercli and settle whether every rule a deletable test proves has a named core row (cards 1-10) or flow step (cards 12-14 and 17-20). Include comments elsewhere in the repository that name a deleted test or fixture as their proof."
  Only the changed hunks of cards 15 and 21 were judged, for the same reason.
- "Cards 11-22, engine fixtures: for each fixture builder and fake in internal/websterengine, settle which card removes, keeps or moves it, and whether a keep-list in card 15 or card 21 contradicts another card's claim."
  Not driven: the changes to card 15 alter no keep-list and no builder's fate.
- "Cards 16-20, the CLI rig and flows: for each step, settle which setup it needs (environment variables, HOME and state directories, installed tools, extra branches, config the rig's base must carry) and whether the rig or the card names it, which steps touch process-global state and so cannot be parallel, and in what order wiring and environment changes must happen."
  Driven for the steps the changed hunks of cards 16, 18, 19 and 20 touch, not for card 17 or the unchanged steps.
