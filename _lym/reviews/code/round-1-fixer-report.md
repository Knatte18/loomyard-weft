---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The whole scope is set in the command's front (cli.go, overWholeTier), not in runTest: the detached runner gets no strand name (detachfront.go drops it), so a run agent's capped call is no run agent's call inside runTest, and the proposed place left the call on the diff scope."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer report, round 1

## What changed

- F1: the rendered one-test call carries `--all` wherever it names no target, and such a call runs over the whole tier.
  Updated the expected calls in `cli_test.go`, `wiring_darn_test.go` and `docs/dotnet-hub.md`, and added a step to `TestGateTest_ScopeFlows`.
  Fact the review left unverified: `AllScopeChecksDiff` and `NarrowableTiers` both do nothing without a gate key, as read in `internal/gatecore/scope.go`.
- F2: the nextest check refuses an attached `-E<expr>` word;
  planning refuses a call's filterset beside one in the tier's command;
  a `billed: false` pytest tier without `{targets}` no longer loads, and the pytest form without targets is gone.
  Also updated `template.yaml`, the `gateslot` package doc and `docs/rust-hub.md`.
  Facts: <https://nexte.st/docs/filtersets/> says several `-E` flags run the union.
  The pages read do not say whether `-E<expr>` is accepted, nor whether pytest runs a path beside a node id; neither was run.
- F3: the card fixer's body says how to re-run a `tier3` failure the gate takes one test at a time.
- F4: the gate carry rule names the billed tier, not `tier3` as such.
- F5: a gate call in a task body keeps quoted values whole, and in prose keeps the value after a runner flag.
- F6: both ways forward name the one-test call on an unbilled `tier3`.
  `WithoutPassedTests` only replaces the old filter text in the call, so the new call passes through it unchanged.
- F7: the pytest, vitest and nextest refusals say to write another option's value in the option's own word.
- F8: the Go target `all` and a vitest file name that opens with a dot are refused, and `doc.go` states the remaining bound.
- F9: the `--copies` refusal asks for a tier that is not billed.
- F10: the run-call spec and the `lym loom decision add` help cover several tests of an unbilled `tier3`.
- F11: the plan spec says when tier 3 is an ordinary tier.

No new top-level test function or test file.

## Red checks

The tests were added or changed before the code, and each failed on the unfixed code:

- `TestCallRefusals`: the rows with a new expected call or clause printed the old text,
  and `unbilled_nextest_tier3_second_filterset_attached` got no refusal.
- `TestPlanTierRuns`, the filterset row: `planTierRuns() error = nil`.
- `TestLoadConfig`, the pytest row: `LoadConfig() error = <nil>`.
- `TestRunTierCopies`, both refusal rows: the old message.
- `TestStepsWarningNamesAGateCallTheGateRefusesARun`, both new rows: a warning where none was wanted.
- `TestWire_RecipeSeams`, the unbilled `tier3` row: the call without `--all`.
- `TestGateTest_ScopeFlows` (tier1), the new step: only the guard step ran.
  It failed the same way with the fix placed in `runTest`.

## Verification

`lym gate test --guards` over `gatecli`, `gateslot`, `boardengine`, `loomcli` and `langtable` passed, and so did `lym loom lint-comments`.
`TestGateTest_ScopeFlows` passed through `--tier 1`.
The one gate run covered the whole change set before the commits were made, one commit per file group;
F1, F2, F6, F7 and F8 share a commit.
The self-check change to `outsidesteps.go` got its own gate run over `boardengine` and its own commit, and has no test of its own.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW, `gateCallWords` cuts a prose call at the word right after `--`: fixed as proposed by the review's F5 wording,
  by dropping the exclusion of `--` that this round had added.
- fix-proposal also noted, outside its lens and not as a finding, that `internal/gateslot/reinterpret.go` still says `harden-live` must name one tier below `tier3`.
  This round did not change it: it is the one-time rewrite of a retired key, which the review rejected for change.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
