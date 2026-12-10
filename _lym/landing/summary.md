# loomcli parent push tests as four parallel flows, rules made pure

`TestParentPush_FlowOverOneHub` ran thirteen scenarios one after another over one hub copy,
the longest serial chain in `internal/loomcli`'s integration tests.
This change splits it into four flows that run in parallel.
It also moves the rules that only hub tests held into pure functions with table tests:
the parent push reads go to `internal/runpusher`, and four `lym loom` verb rules go to `internal/loomcore`.

## What changes

- **Four parent push flows**, each over its own copy of the four-pair runs template:
  - `TestParentPush_HeldLandingsSettleWithTheirDoneWrites` covers held landings released once origin answers, the pruned and done runs' landings and the failed done write.
    It also holds the landing whose done write failed and that is not pushed behind an origin that moved ahead (`ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin`),
    and the done run's landing recorded again;
  - `TestParentPush_DroppedAndUnrecordedLandingsOnThePrime` covers the reset that waits out a dirty file and a held parent lock, and the landing no entry records;
  - `TestParentPush_LandedRunsOwnedElsewhereAreHandedOver` covers the hand-overs and the failed hand-over;
  - `TestParentPush_ABeamMembersLandingIsPushedThroughTheBeamsOwnTarget` covers a beam member pushed through the beam's own target.

  Every origin in these tests is a local path, which waits on no host backoff, so no flow waits on another's push.
- **Three scenarios go**: the prime owned elsewhere, the dropped landing under a newer one, and the beam parent's dropped landing.
  `internal/runpusher`'s `TestDecideParentPush` and `TestParentOwnedRefusalNamesTheAdoptOfItsSubject` hold their decisions,
  and the kept scenarios show their git effects.
  The done run that later scenarios land again is now the first scenario's newer run.
  The unused `newParentFixture` goes.
- **`internal/runpusher`** gains two functions in `parentpushread.go`, each with table tests, that `internal/loomcli/landingparentpush.go` calls:
  - `DecideParentPushRead` decides whether a landing tip is still owed and whether a refusal of any class counts for the parent;
  - `StandingFailedPush` picks the failed-push record that stands for a parent's code or records branch, owed or refused.
- **`internal/loomcore`** gains four files of pure functions, each with table tests, called by the code they came from:
  - `riskbudget.go`: the unknown risk profile refusal, the hard cap below the budget refusal and the hard cap's way forward, called by `withRiskBudget`;
  - `entrylabels.go`: whether an entry's labels let a red-first lift pass a closed scope, called by the decision verbs;
  - `treescope.go`: how a darn verify site runs over a diff a tree map may scope, and its command, called by `darnTreeScope`;
  - `subjectpath.go`: how a document subject hashes each path and which plan files it hashes, called by `documentSubject`.

  The hub steps whose rules moved go:
  the unknown profile and the hard cap below the budget in `TestWithRiskBudget_FollowsTheTaskChange`,
  the second label in `TestEntryLabels_ReadsTheRunsBoardEntryAtEachCall`,
  and the pair with no commit in `TestDarnTreeScope_ClassifiesAtEachCall`.
- The study preamble in `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` and its `docs/research/README.md` entry record this change and its figures.

No production behaviour changes.

## Design decisions

- `TestLocalLanding_FlowOverOneHub` keeps every step.
  Each one proves a git effect or a seam's wiring over real paths that no other kept step shows:
  the detached restore, the push lock wait, the owed chain, the transient stop and the refused push's way forward.
  The step whose value is closest to a pure decision is the trail landing that waits for an owed push before the lock.
  No pure test holds that wait, so cutting it would lose the rule.
- `subjects_integration_test.go` loses no step, since none of its steps tests the document subject's path classification.
  `subjects_test.go`'s `TestDocumentSubject` already covers it over plain directories.
- The judgement of whether a parent is ahead of origin by owed tips alone stays in `fabriccore.OnlyTips`, its existing pure core.
  Moving it out of fabric would need a fabric read of the commits past upstream, and this change makes no fabric change.
- `StandingFailedPush` keeps the old loop's matching exactly, so an empty records branch is still compared as given.
- Of the speed study's decisions, this change carries:
  - D1 for its own flows: the 6 s bound per flow and the traced git process count;
  - D2's step rule over the parent push and local landing flows, with `ALandingOnOriginWithItsDoneWriteFailedIsNotPushedBehindOrigin` a named step;
  - D3's `internal/runpusher` and `internal/loomcore` extractions;
  - D5 in full;
  - D6's moves to `internal/loomcore` and the cut of the hub steps whose rules moved;
  - D10's study update.

  A later change carries the rest of D1, D6, D7, D8 and D9.

## Figures

All runs ran alone on one machine, with `-count=1`.
Another run counted as overlapping when it held a test slot at the call's start or end, or when its run record's span crossed the call's.

- One verbose package run at a 1-minute load of 8.5 on 12 cores took 10.6 s.
  It read `TestParentPush_HeldLandingsSettleWithTheirDoneWrites` 4.61 s, `TestParentPush_LandedRunsOwnedElsewhereAreHandedOver` 4.57 s,
  `TestParentPush_ABeamMembersLandingIsPushedThroughTheBeamsOwnTarget` 2.50 s, `TestParentPush_DroppedAndUnrecordedLandingsOnThePrime` 2.43 s
  and `TestLocalLanding_FlowOverOneHub` 5.24 s.
  None was above 6 s, so none needed a run alone.
  No package run measured the single flow alone before this change.
- Git processes in one traced package run: 15,587 after.
  The before figure, 16,063, is the traced count at `314b09edf`.
  This change's base differs from that commit only under `docs/research`.

## To check by hand

- With the prime owned elsewhere, the dropped landing under a newer one and the beam parent's dropped landing held only by pure tests,
  a regression in how the pusher wires those refusals shows only at a real push.
- The removed pair whose dropped landing is not recorded again had no other test, and that loss is accepted.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
