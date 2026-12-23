# Remove Webster and build every plan with Weaver

LoomYard had two implementers that could build an approved plan: Webster, one session that forked per batch, and Weaver, one cold strand per batch.
Weaver is the default and does the same job, so Webster is removed whole and the `Implementer` row always builds Weaver.

## What changes

- `internal/websterengine`, `internal/webstercore`, `internal/webstercli` and the `lym webster` command are gone.
  So are Webster's row producer, stencils, spec, sandbox suite, `tools/forkaudit`, the calibration part of `tools/tokencount`, and the hook that refused forks inside a Webster batch.
- The `arras.implementer` setting and the recipe key `implementer_setting` are gone, along with the check that kept one run on one implementer.
- What Weaver used from the removed packages moved: its git reads and rename tooling to `internal/weaverengine`, and `ParseVerifyFailures` to `internal/runplan`, where the landing and the failure trace also read it.
- Code in shared packages that only Webster called is deleted, among it the suspect-path scan and strand wait in `internal/runplan`, the read-only command classifier in `internal/fabricengine`, and the incremental fork audit in `internal/shuttleengine`.
- Docs, PATTERN pages, prompts and the glossary describe Weaver alone.

## What a user of an existing hub sees

- A hub config that still holds `arras.implementer`, or a `webster.yaml`, loads. `lym config reconcile --apply` removes both.
- The gate key `webster` is now `weave`, and a hub keeps the tiers it set under the old name. The key `webster-fix` is dropped.
- In `agents.yaml`, the role `webster` is now `weaver` for skills and effort, and the values move with it.
- A run that Webster has begun cannot continue on this version. A finished one needs no reader.

## Design decisions

- **Weaver gains one check.** Webster refused a batch that committed a secret file, and that protection must not disappear with it.
  Weaver now does not record a batch whose commits add a path that `internal/secretpath` or `fabric.yaml`'s `secret_paths` matches, also when a later commit deletes the file.
  A hit stops the row for a human instead of trying the next model. This is the one intended change in how Weaver behaves.
- **Two Webster checks are not carried over:** its check of a merge that a verify fixer made, and its audit of session transcripts.
- **The plan executor's halt reason is gone from plan review.** Only Webster wrote it; Weaver sends a plan conflict through its own record.
- **`wide` and `cautious` stay as batch profiles,** since a hub may name either in `weaver.batch_profile`. The `batch` gate key also stays, though nothing in the code picks it now.
- The words "webster" and "merriam" remain only in the key moves and their tests, in recorded test data, and in dated measurements and research.

## Tests

The tests of the removed packages go with them. Tests of code that stays moved beside it: `TestParseVerifyFailures`, `TestFingerprint`, `TestRestamp` and the two `TestStorePlanBaseline` tests to `internal/runplan`, and `TestCommitsNamedBy_OneBatchCheck` to `internal/weaverengine`.

New top-level tests:

- `TestNewGit_ReadsARepository` and `TestNewGit_MergeRejectionAcceptsOnlyACleanParentMerge` in `internal/weaverengine` cover the git reads that moved there; the package had no test over a real repository for them.
- `TestRunState` in the same package replaces `TestActive` and covers reading the run state and refusing a corrupt file.

Removed from packages that stay:

- `TestImplementerGuard`, `TestImplementerBlocks`, `TestImplementerRunRecords`, `TestImplementerEntry_RefusesAnUnusableSetting` and `TestConfigTemplate_ImplementerDefaultsToWeaverAndAcceptsALocalValue`: the choice they tested is gone.
- The `TestWebsterProducer_*` tests, `TestDecideWebster`, `TestWebsterEntry_GateKeys`, `TestWebsterGeometry`, `TestWebsterSeams_FieldsNonNil` and `TestWebsterRetiredSteps_*`: Webster's own wiring. `TestWeaverProducerClaimsThePlanConflict` covers the shared plan-conflict claim.
- `TestHaltReason_RoundTrip`, `TestLastTurnMessage`, `TestAuditForksIncremental_SeenSetFiltering` and `TestAuditForks_WriteEventsCarryTimeAndResult`: the code is gone. `TestAuditForks_FullLayout` and `TestAuditForks_ParentWritesAndBashInOrder` still cover the fork audit that review rounds use.
- `TestResolveStandalone_PlanRules` and `TestSamePlanDirAndResolvePlanDir`: only `lym webster` took a plan directory.
- The `tools/forkaudit` tests, and the calibration and profile tests of `tools/tokencount`: the code is gone.
- `TestPeakContext` and `TestProfileWeights` are now `TestEstimate` and `TestProfileCoefficients`, with the same expected values read through the batchifier.

## Not run

Every changed package builds and passes `go vet`, and the check that no production function is reachable only from tests passes.
The slowest tests were not run, and neither was a real plan with Weaver on this version.
`TestRunAlone/MemoryCapped` in `internal/testcover` failed once in a full run on a host without a systemd user manager and passed when run alone there; nothing here touches that package.
Before upgrading a hub, run `lym config reconcile` there without `--apply` and read what it would remove.

## Found and left alone

- `resolveChildRecipe` in `internal/battencli/overview.go` has a duplicated doc comment.
- `tools/tokencount` counts Weaver's strands under `Other`.
- `Batcher.Batch` always receives an empty start base now.
- No test reads `internal/shuttleengine/claudeengine/testdata/settings-golden.json`.

## Merge danger

**Door:** one-way
**Blast radius:** weaver
