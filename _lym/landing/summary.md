# Replace webster's narrow tests with broad flows over a pure rule core

The tests of `internal/websterengine` and `internal/webstercli` had grown large,
and many of them proved a decision only through a repository, a hub or a hand-written git fake.
Those decisions move into a new leaf package, `internal/webstercore`, where table tests hold them,
and a few broad flows over real git prove that reads, decisions and effects wire together.
No behaviour of a `lym webster` verb is meant to change.

## Design

- `internal/webstercore` imports only the standard library and does no I/O.
  `websterengine` and `webstercli` read the run, hand in plain facts and act on the choice, refusal or path list returned.
  Where reads depend on one another, the facts say which read is due next.
- Each package has one shared rig (`broadrig_test.go`) and a few flows: batch bracket, verify gate and reset in the engine;
  bracket verbs, reset, wiring and `verify` at the CLI.
- The fake git and code-index stand-ins remain only under the tests that still need them, such as record-batch,
  recover-batch and the pre-spawn run refusals, until a stand-in for the LLM exists.
- A new test in each of the two packages caps its fixture builder call sites.
- `PATTERN-leaf-packages` gains a `webstercore` section, and the docs and guards that named moved or deleted tests follow.

## Figures

Lines of `_test.go` files and top-level test functions, on the merge base and on this change:

| Package | Lines before | Lines after | Tests before | Tests after |
|---|---|---|---|---|
| `internal/websterengine` | 26262 | 18543 | 224 | 110 |
| `internal/webstercli` | 8853 | 6466 | 96 | 56 |
| `internal/webstercore` (new) | none | 1002 | none | 11 |

Git calls of the integration tests on this change are 1351 for `websterengine`, 1957 for `webstercli`
and none for `webstercore`, measured 2026-12-20.
No figure from before the change is recorded, and neither is the test count or start time of the measuring run.

The unit and integration test cost baselines of all three packages were raised:

- `websterengine`: the batch bracket flow over real git was added before the narrow tests it replaces were deleted.
- `webstercli`: the broad flows and their rig likewise landed before the narrow tests were deleted.
- `webstercore`: the package is new, and the recorded reason is its table rows for the secret-path
  and post-batch outcome rules.

The redundancy report run right after the cut printed `redundancy: internal/websterengine (109 tests)`
and `redundancy: internal/webstercli (55 tests)`.
A later report over the final test counts lists these candidates:

- `websterengine`: `TestCheckParent_KeysDistinctAndStable`, `TestWebsterGeometryHelpers`,
  `TestRebaseline_AfterRecordBatchBoundBegunCard_Regression330` and `TestRecoverBatch_AmendedCards`.
- `webstercli`: `TestCardFixerOn` and `TestWire_StandaloneMode`.
- `webstercore`: `TestWayForwardSteps`.

## To check

- The unit tests of `websterengine` and `webstercli` made no git call when last measured, on 2026-12-19,
  before the later test fixes.
- `docs/benchmarks/test-redundancy.md` is not refreshed, so its webster sections can name deleted tests.
  Its header states the tags `integration,tmux`, which judge only the unit tests.
- Some assertions were dropped and no kept test holds them:
  - the `report_archived`, `later_target_removed` and `card_amended` flags in record-batch's JSON answer;
  - the `archived_report`, `rename_tool_missing`, `plan_drifted` and begin-batch `recovery_exhausted` fields;
  - accept-audit's `next` field;
  - the batch checks a recovery attempt keeps from earlier attempts;
  - the verify report's contents, fix-commit notes and card hint;
  - the way-forward text and re-run after a failed records sync or reed boot, and after an unknown batcher profile;
  - the removed-card and done-batch refusals at the rebaseline verb, which are now tabled in the core.
- The suspect-path rules of `internal/runplan/suspect.go` have no test of their own.
  `TestBracketFlow` covers batches run out of number order and a subdirectory pane directory.
  Its blob check calls `runplan.SuspectBlobs` directly, so nothing holds that the blobs recorded when a batch fails
  are read against the pane directory.
- Audit severity over real worktrees (`ClassifyViolation` in `internal/websterengine/audit.go`) rests on a table step
  in `TestBracketFlow`; check that its rows cover the worktree and linked `_lym` cases.
- A verify that fails through `NewVerifyGate`, with its report and fixer route, rests on one step of `TestVerifyGateFlow`.
- The mid-merge refusal over real git rests on the merge step of `TestResetFlow`
  and on the re-check step of `TestBracketFlow`.

## Merge danger

**Door:** two-way
**Blast radius:** webster
