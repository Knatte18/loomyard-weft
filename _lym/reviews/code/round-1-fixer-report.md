---
dispositions:
  - id: F1
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The state records the released proposal's hash (parts_released_hash) in place of the proposed parts_released bool. A bool is per run, so a second beam filing in the same run, such as after a goto to Raddle-Write, would skip its release and leave its tasks draft."
  - id: F5
    disposition: fixed
---

# Fixer report, code review round 1

## Changes

- F1 (`9c2dea487`, `18372f0a0`): `offerDrafts` reads the raddle store at `config.Path`,
  and `planOffers` leaves out every draft task the store lists as filed.
  A project with such a draft member is not offered, since its release would release that draft.
  `internal/autonomyengine/doc.go`, `docs/overview.md` and the change description say so.
  The review named a `planOffers` table test, which does not exist;
  the rows are in `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull`, one filed draft on its own and one in a project.
  Red-checked: with the filter removed, the test failed, offering `split` and `pieces`.
- F4 (`c91147d5e`, `5648cac1c`): `finish` releases a beam's parts only when `parts_released_hash` differs from the proposal's hash,
  and records the hash after the release.
  `TestRaddleFile` asserts the release count on each halt-and-retry row,
  and that another proposal's mark holds back no release.
  Red-checked: with the guard removed, the `notify` and `end_entry` retry rows failed on a second `release_parts`;
  with the guard testing only for an empty mark, the beam shape row failed with no `release_parts` step.
- F5 (`f2e2dc34a`): `RaddleFile.ReleaseParts` is in the `requireSeam` list,
  filled in `envkit` and the `shedrecipe` fixture, and listed in `battencli`'s `intentionallyNil`.
  No test assertion changed.

- Gate repair: the verify run failed `TestGofmt_ModuleFilesAreFormatted` on `internal/loomshed/raddlefile_test.go`,
  where the F4 test edit had dropped a space.
  `lym loom fmt` fixed it, in its own commit.

A tier 1 run over `autonomyengine`, `loomshed`, `shedrecipe` and `loomcli` passed before the formatting repair.
`battencli` and `testkit/envkit` passed in the earlier tier 1 run and were not changed after it.
After the repair, tier 0 over `loomshed` and `testkit` and the module's guard tests passed.

## Self-check

- fix-code-consistency, MEDIUM, `docs/overview.md` offer paragraph stale: fixed.
- fix-code-consistency, LOW, change description missing the tests and the state key: fixed.
- fix-code-correctness, MEDIUM, release mark per run: fixed.
- fix-proposal, MEDIUM, release mark not tied to a proposal hash (same defect): fixed.
- fix-proposal, LOW, a renamed filed draft is offered: fixed-differently.
  The claims now say "a draft the raddle store lists as filed", which the code holds.
  The behaviour stays: the store keeps the old slug after a rename, so the renamed draft can be offered, and the orch judges that offer.
- fix-proposal, LOW, the `offerDrafts` doc overstated: fixed.
- fix-proposal, LOW, hand-written siblings of a filed draft are withheld and no text said so: fixed.

The notice mark `notice_sent` is also per run, as it was before this round; it is unchanged.

## Disputed

## Deferred

## Rulings
