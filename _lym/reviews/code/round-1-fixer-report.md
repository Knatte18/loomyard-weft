---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## What changed

- F1 (`ed19bc6a9`): `farmcore.ReplaceFacts` gains `AwaitsOwnRelease`.
  `ReplaceListener` ends and restarts such a listener when it relays no run, and leaves it when it does.
  `decideListenerReplace` sets the fact from `record.HeldFarms()`, which covers every peer's farm.
  The verb's help, `internal/gatecli/doc.go`, `docs/overview.md` and the change description say so.
- F2, F3 (`e11a20a31`): the cause names the gate key through `gateslot.ReleaseGateKeyName()`.
  The `farmPinned` doc, the `GateHostFarm` doc and the `gate_host` template comment state the release-gate exception.
- F4 (`f0c263e97`): a farm with a pin or refusal cause is not marked `AwaitsOwnRelease`.
  No test was added for it, since routing is unchanged.
- F5: the change description's door is `one-way`.
  `lym loom validate-description` passes.
- Self-check fixes (`b586a2d35`): described under Self-check.

## Red checks

- `TestReplaceListener` (`lymnet/farmcore`), rows `AFarmAwaitingTheReleaseWithNoActiveRun` and `...WithAnActiveRun`:
  run before the implementation, both failed with `ReplaceStart` in place of the wanted decision.
- `TestListenerLeaserFarm_AConnectedFarmThatTakesNoRunIsRefused` (`internal/gatecli`):
  with the line that sets `facts.AwaitsOwnRelease` removed, it failed with `ReplaceStart`, wanting `ReplaceEndAndStart`.
  The line was restored and `git diff` was empty.

The last `lym gate test --guards` over the four changed packages passed on the final tree.

## Self-check

- fix-code-correctness, LOW, the docs' "in the same way" said an awaiting listener with an active run drains: fixed.
- fix-code-correctness, LOW, the replace wiring was untested: fixed.
  `decideListenerReplace` now takes the function that names the installed lym,
  and the existing gatecli farm test asserts the decision.
- fix-code-consistency, MEDIUM, the same "in the same way" sentences: fixed, merged with the first line.
- fix-code-consistency, LOW, `lymnet/farmcore/doc.go` still said "leave it to drain": fixed.
- fix-code-consistency, LOW, the `ReplaceListenerVerb` doc named only another binary: fixed.
- fix-code-consistency, LOW, three further farm-host descriptions lacked the release-gate exception: fixed.
- fix-proposal, LOW, the F3 wording kept "never" and "only" ahead of the exception: fixed.
- fix-proposal, LOW, one peer's active run leaves the listener, so an awaiting peer gets the release only at its next
  connection: fixed by stating that limit in `docs/overview.md` and `internal/gatecli/doc.go`.
  The finding proposed recording it rather than changing the code.

## Remaining limit

While the listener relays any run, `replace-listener` leaves it, and a farm awaiting the release keeps its mark
until it connects again.
Release gate calls keep running on this machine until then.
Closing this needs the listener to report a newly held release to a connected farm.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
