# loomcli: records, await and pusher rules to loomcore; PATTERN-loom-core

`internal/loomcli`'s hub tests spent most of their git calls proving rules that need no hub.
This change moves the rules the `decision`, `start`, `resume`, `goto` and `pusher` verbs decide over what they read
into `internal/loomcore` with table tests,
cuts the records, history, await and pusher hub tests to the steps that need real git,
and adds `PATTERN-loom-core` so the split holds.
Loom's behaviour is meant to be unchanged: the verbs keep every read, in the same order,
and every refusal, way forward and notice keeps its words.

## What changes

- **Decision records.** New `loomcore` files hold:
  - the refusals of a `decision add` or `replace` over a record its record row wrote (`DarnRecordRefusal`);
  - the checks of a call's entries and `--drops-create` targets;
  - the `Lym-Record-Replaced` trailer's value and the cut of the record's history at its newest replace (`RecordHistoryFrom`);
  - the seed's recipe and driver choice, and the bootstrap commit's pathspec.

  Where a refusal turns on reads made one after another, the facts say which read is due next,
  so the verb reads the committed copy and the history only as far as before.
  `decision.go` shrinks from 2154 to 1953 lines, and its file-length entry follows.
- **Await, park and pusher.** New `loomcore` files hold:
  - the pre-push check's skip choice, how it settles a stop (halt, pause, or let the pusher's push go on), and the notice of a pause;
  - which pushers pass the hub's pause gate;
  - what `resume` and `start` do with a run's driver, from its locks, strand and park marker;
  - the park wait's pause schedule;
  - a written goto's after-move choices and their refusals.
- **Hub tests.** The records, history, await and pusher tests drop the steps whose rules now live in `loomcore`
  or in the package that owns them, and the steps that entered below the verbs' wiring.
  They keep the steps that need a real commit, merge, merge base or push.
  `arrasrecord_integration_test.go` goes: it asserted only refusal texts `loomcore` now decides.
  Two tests are renamed to what they still cover:
  `TestAwait_AheadAwaitMergesAndSettlesOverARealHub` and `TestAwait_ParkedRunGotoLeavesTheRunPausedOverARealHub`.
  `TestNewPrePushCheckSkip` becomes `TestPusherVerbDeps_GuardPushesUncheckedOnAPausedPairWithOriginUnreachable`,
  which runs on the template pair instead of two added pairs.
- **Builder cap.** The cap on the package's fixture builder call sites drops from 324 to 228, the count its scan finds.
  `export_test.go` is unchanged, since every export still has a test that uses it.
- **PATTERN.** `PATTERN-loom-core` and `pattern/PATTERN-loom-core.md` state the split:
  a loom verb's rule is a `loomcore` function over the facts the verb read, with table tests;
  `loomcli`'s hub tests are broad flows through the verbs, their exported functions, their deps constructors and wiring members;
  a test of a rule `loomcore`, `landingshed` or `runpusher` decides is deleted;
  and a goto guard whose refusal text or lazy read belongs to another package stays in `loomcli`.
  To keep `PATTERN.md` under its headroom line, four entries say the same rule in fewer words:
  `PATTERN-tent-git-writes`, `PATTERN-shuttle-provider-seam`, `PATTERN-strand-broker` and `PATTERN-hub-events`.
  The detail they drop already stands in each one's background file, which for `PATTERN-hub-events` drops it from its restated opening line too.

## Figures

Git calls of `internal/loomcli`'s tests, each family run alone at tier1, before and after this change:

| Run | Before | After | Bar |
|---|---|---|---|
| Records (`TestRecordsFamily_\|TestDecisionAdd_ArrasRun\|TestSeedAndCommitBootstrap_`) | 863 | 696 | 700 |
| History (`TestHistoryFamily_`) | 433 | 409 | 500 |
| Await (`TestAwait_`) | 1,368 | 687 | 1,000 |
| Pusher (`TestPusher\|TestNewPrePushCheckSkip\|TestWaitForFixtureProcesses`) | 359 | 243 | 723 |

The whole package after this change:

| Tier | Git calls | Processes | Tmux servers | Sleep seconds |
|---|---|---|---|---|
| tier1 | 7,897 | 7,904 | 0 | 0 |
| tier2 | 9,571 | 9,642 | 4 | 12 |

The package measured 19,376 git calls at tier1 and 21,703 at tier2 on 2026-12-17, on an older commit, before the shared hub templates landed.

## Design decisions

- The approve and seed steps of the stored record (`approveDiscussion`, `seedDiscussedRecord`) stay in `loomcli`:
  what they decide is how to treat a read or write error, with no choice over read values left to move.
- The pre-push check's stop verdict, `stopReason`, stays in `loomcli`, since it reads the origin reconcile's report types;
  the action on a stop and its notices moved.
- `resolveSeedRecipe` stays as the one place that binds the tapestry default to `loomcore.SeedChoice`, which its callers share.
- The goto snapshot step of the records test keeps its one goto onto Drift-Recheck:
  it proves the goto hook sets the judge snapshot aside even when its park-mark step fails.

## To check by hand

- The records test no longer drives a commit over a stopped cherry-pick in the records repository.
  That a cherry-pick in progress is no merge is `fabricengine.MergeStateActive`'s reading, and no `fabricengine` test pins it.
- The records test no longer drives the rename of a review round's record through the commit-status seam.
- `TestAwait_AheadAwaitMergesAndSettlesOverARealHub` now expects two records commit subjects after the merge, settled and merged,
  where it expected a third that cleared the park mark the dropped park step had set.

## Merge danger

**Door:** two-way
**Blast radius:** loom
