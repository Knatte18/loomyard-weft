---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed cause appended the buffer's whole text, which is the JSON envelope output.Err writes; the fix decodes the envelope's error field and appends that, and keeps the plain cause when the context was cancelled."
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
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- F1, F8 (`internal/gatecli/farmroute.go#rerunOnLocalSlots`): `acquireSlot` writes to a local buffer, so no error envelope reaches the call's stdout.
  A failed acquire on a live context returns the cause `it took no slots on this machine: <error text>`, decoded from the envelope; a cancelled context keeps the plain cause.
  A build `runBuild` refuses returns `the build on this machine could not run: <refusal>`; a failed build keeps its old cause.
  Commits `07907efce` and `0310387bf`.
- F2 (`internal/farmserve/scheduler.go`): `drainRefusal` names a handshake version or slot count.
- F3, F10 (`docs/gate-farm.md`): the slot-count paragraph states the start-and-drain replacement; the budget re-run paragraph names the local re-run after a farm refusal.
- F4 (`internal/farmserve/handoff_integration_linux_test.go`): the join subtest starts its first server with `DefaultSlots(runtime.NumCPU())+1` slots.
  Red-checked through `lym gate test --tier 1 ./internal/farmserve -- -run TestHandoff/ASecondStartJoins`: with `Slots: opts.Slots` put back in `handOff`, the subtest ran and failed ("the farm server did not exit").
  The break was restored and `git diff` was empty.
- F5, F6 (`_lym/landing/summary.md`): the last design-decisions bullet and the Handoff bullet name the `-slots` count; the door is one-way.
  `lym loom validate-description` answers ok.
  Not committed, as the file lies under `_lym`.
- F9 (`cmd/lymfarm/main.go`): the package doc names the slot-count drain, in lines `lym loom lint-comments` accepts.

F7 is a `decision`-class finding held by the parent, so it is left out.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: LOW, F1 appended the raw JSON envelope to the void cause; fixed with my own change (decodes the `error` field), commit `0310387bf`.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
