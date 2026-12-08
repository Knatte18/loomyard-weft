---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed parks.Of(slug) check misses a project whose draft member alone is parked: the project slug answers no park, yet the member's park enters the fingerprint, so its unpark would still make the project due at once. The wait is dropped instead when any draft task the slug names, itself or a member of the project, stands under a park, read through parks.Of on each such task, which also covers a park inherited from a project."
  - id: F8
    disposition: fixed
---

# Fixer report — code review round 1

F4 is `decision`-class and went to the parent; this report leaves it out.

## Changes

- **F1** (`887a2bcd3`): `contracts/stencils/autonomy/autonomy-kind-draft-offer.md` now orders each still open draft released "from this offer or another" that shares a module label, so drafts within one batched offer get an order too.
- **F2** (`fef842933`): `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` ticks once more, a window after `lone` returns, so a fresh wait for `lone` would show in the mail.
  Red-checked: with `offerDrafts` keeping an `Offered` entry only for a planned slug, the test failed at `release_test.go:176` with an extra `[lone]` offer.
- **F3** (`67d42192f`): the released-draft guard in `TestModule_MailsTheOrchNothingForAReleasedDraftOrAnAgentWaitingOnItsAnswer` matches the prefix `[autonomy] draft-offer` without the trailing space.
  Red-checked: with `offer`'s mail-time recheck disabled, the test failed at `module_quiet_test.go:55` on the batched `[autonomy] draft-offer: …` line.
- **F5** (`a389343bc`): `send`'s doc says an item about no entry, such as an offer of several drafts, carries neither run nor slug.
- **F6, F7** (`00355b0d8`, one group since both change `release.go`):
  - F6: after `send` succeeds for an offer of several units, `offer` records one event per unit naming its slug.
  - F7, fixed differently: `offerDrafts` drops an unplanned pending entry while any draft task its slug names stands under a park, and its doc says a park drops the wait.
- **F8** (`0883db26d`): `KindDraftOffer`'s and `AutonomyKindDraftOffer`'s docs describe an offer of several drafts, one line each.
- **Self-check fix** (`8de647362`): `dispatch`'s doc now matches `send`'s on a forward about no run.

The tier1 gate over `./internal/autonomyengine` and `./contracts/stencils` passed before the commits.
Every break made for the red checks was restored, and `git diff` was empty afterwards.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, LOW: `dispatch`'s doc at `internal/autonomyengine/module.go:131` still says every forward carries a run or slug. Fixed in `8de647362`. It duplicates the next line.
- fix-affected-set, LOW: the same `dispatch` doc twin of F5. Fixed, merged with the line above.

## Disputed

None.

## Deferred

None.

## Rulings

None.
