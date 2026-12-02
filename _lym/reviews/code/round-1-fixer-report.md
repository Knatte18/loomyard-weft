---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed edit skipped empty maps in `refuseMovedAcross`, which left `loom: {discussion: {}}` refused by the strict local load, since `MoveRunSettings` keeps an empty area. Instead `PrepareRunSettings` drops an empty area at an old name (`withoutEmptyOldAreas`) before any refusal, on both the registered and the unregistered branch; a retired module left with no key is dropped with `continue`."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: deferred
    reason: "The scalar-over-area half is pinned by a new `TestMoveBetween` row. The area-over-scalar half needs the author to accept loosening the `a non-mapping on the new path is refused` row so `MoveBetween` drops the leaf instead of erroring; the parent must record that choice, and whether a scalar where the template has an area can pass the strict load before a reconcile is unverified."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- Gate repair: the first doc line of `withoutEmptyOldAreas` reached the 120-character cap and now reads `returns keys without every empty object that sits at an old name of module, at any depth.` The `internal/configreg` gate then passed.
- F1 (`18f49042e`, `82969780c`): `internal/configreg/runsettings.go` gains `withoutEmptyOldAreas`, which removes an empty object whose path is an old name of the module, either an entry of its own `MovedKeys` or an answer of `movedAcrossName`.
  `PrepareRunSettings` applies it to the registered module's keys and to an unregistered module's keys, and drops a retired module left empty.
  An empty object at any other path stays for the module's own checks.
  `refuseMovedAcross` recurses into empty maps and refuses nothing for them.
  The `TestPrepareRunSettings` row `an empty retired module and an empty old area are read without a refusal` covers `tapestry: {plan: {}}` and `loom: {discussion: {}}`.
  Red-checked: with the registered-branch prune removed the row failed on the `loom.discussion` refusal; with the unregistered-branch prune removed it failed on the module-not-registered refusal of `tapestry`.
- F5 (`18f49042e`): `RetiredModules()` is computed once per `PrepareRunSettings` call and passed through `refuseMovedKeys`, `refuseMovedAcross` and `movedAcrossName`; `CheckSettingKey` passes its own call's result.
- F3 (`b24f7d476`): the `TestMoveBetween` row `a scalar old leaf whose new path is an area in the target is dropped as set` pins the reported `MoveDroppedNewSet`. It covers existing behaviour, so it has no red-check.
- F4 (`91f81c40d`): `loom or tapestry config` became `loom or jacquard config` in `internal/preflightshed/doc.go`, `internal/loomcli/cli.go` and `docs/shared-libs/configengine.md`.
- F2 (`cb8a0b60d`): an empty commit carries one `Loosened-Check:` trailer for each of the two rows, with the move-on-read cause.

## Self-check

- fix-code-correctness, LOW: the retired branch did not prune nested empty areas — fixed (F1 follow-up).
- fix-code-correctness, LOW: the prune could change the meaning of an empty open-map or whole-entry value — fixed differently: the prune is narrowed to old-name paths.
- fix-consistency, LOW: the `PrepareRunSettings` doc line ran over 120 characters — fixed.
- fix-consistency, LOW: `tapestry: {plan: {}}` still hit the module-not-registered refusal — fixed, same change as the first.
- fix-proposal, LOW: the prune was wider than F1 asked for, and dropped `models: {sonnet: {}}` — fixed, same narrowing; an empty object at a non-old path is kept.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- F3, area-over-scalar half: see the disposition reason above. The decision for the parent: accept that `MoveBetween` drops an old leaf whose new path meets a scalar in the target, replacing the `a non-mapping on the new path is refused` row, or keep the error.

## Rulings

None.
