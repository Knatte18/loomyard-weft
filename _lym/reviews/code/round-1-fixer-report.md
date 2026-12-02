---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed sentence ties dag's forming from the cards outside a begun batch to weaver alone, which webster's rebaseline contradicts; the sentence now says each implementer groups only the cards outside a begun batch."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed text names the dag batchifier, but a rebaseline uses the batchifier webster.batch_profile names, which an operator may set to cost; the line names the setting instead."
---

# Round 1 fixer-report

## Changes

- F1, commit `54ea794e1`: `rebaselineBatches` in `internal/websterengine/rebaseline.go` calls `batcher.UnmetDependency` for each kept batch against the tail before the tail is batched.
  A hit refuses, wrapping `ErrRebaselineCardSetChanged`, with the way forward the review proposed.
  `TestRebaseline_CardSet` gains the row "a kept card that depends on a tail card numbered below it refuses".
  The harness applied the default fresh-restart text over a row's own `wantText`, so it now applies it only when `wantText` is empty.
  The unverified covers-only edge was not tested; the row uses an exact-ref edge, which needs no plan directory.
  Red-check: with the guard passing `nil` for the tail, the row fails, because `Rebaseline` returns `ErrBatchOrder` instead of the card-set refusal.
  The guard was restored, and `git diff` was empty before the commit.
- F2, commit `ceb0eca16`, and its self-check follow-up: `contracts/specs/implementer-spec.md` says webster's template names `wide` and weaver's names `dag`.
  Both group cards that touch the same code, `wide` prices each batch at its position in the inherited session, `dag` prices it as a cold session, and each implementer groups only the cards outside a begun batch.
- F3: `_lym/landing/summary.md` says a run in flight keeps its recorded batches, and a later rebaseline regroups only the cards outside its begun batches with the batchifier `webster.batch_profile` names.
  `lym loom validate-description` accepts it.
  `_lym` is not committed.
- Self-check follow-ups, commit `0437788b1`: doc comments of `rebaselineBatches` and `Rebaseline` name the kept-to-tail refusal, the test doc comment and the `wantText` field comment match the harness, and `tools/sandbox/SANDBOX-WEBSTER-SUITE.md` no longer calls `wide` a cost profile.
- Gate repair: the `rebaselineBatches` doc sentence on the kept-to-tail refusal wrapped across two lines mid-sentence.
  It is now two sentences, one per line.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the guard's refusal is missing from the `rebaselineBatches` and `Rebaseline` doc comments and the test doc comment. Fixed.
- fix-consistency, LOW: a row with `wantText` loses the default fresh-restart check. Fixed differently: the field comment now says `wantText` replaces the default; the harness is unchanged.
- fix-proposal, LOW: the guard is undocumented, same as the first consistency finding. Fixed.
- fix-proposal, LOW: the F2 sentence ties grouping outside a begun batch to weaver. Fixed.
- fix-proposal, LOW: the F3 line names dag, but the profile is configurable. Fixed.
- fix-affected-set, LOW: `tools/sandbox/SANDBOX-WEBSTER-SUITE.md:7` calls `wide` a cost profile. Fixed.
- No fork returned no report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
