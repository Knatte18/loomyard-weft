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
    disposition: fixed-differently
    reason: "The proposed error row wants the tick's error, which F8 removes: a failed hub read now holds the starts and fails no tick. The row asserts one read, no start and no tick error."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The view is built with Hub nil and one Warn as proposed. Alone, that shows a task as ready to start while F8 holds every start, so the view also marks each task awaiting a turn as held on an unread beam.hub_max_runs."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "An owner that does not read leaves its run out with one Warn as proposed, except an error wrapping lymcwd.ErrInvalidAnchor, which still fails the read: battenRunsWhere in internal/battencli/dobbyreads.go documents that an invalid anchor marker is never skipped."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

## Changes

- F1: `beam.hub_max_runs` is `CategoryMachine`.
  `TestModules_EveryTemplateKeyClassified`'s record lists it for beam as a machine key and as locally denied.
  No test set the key in a local layer.
- F2: `battencli.HubSlots` counts a done run only while its driver lock is held, with rows for both cases.
- F3: `internal/dobbyengine/doc.go` and the change description state the overshoot bound the code gives.
- F4: the change description's Merge danger reads `one-way` and `hub`.
- F5 (differently, see above): `TestStartReady_HubMaxRuns` counts hub reads, and has rows for no ready task and a failed read,
  and a subtest for the resume line.
- F6: rows for the pawl run without its hold, `Ready()` under the hub cap and a board refresh on a write of the key.
  The unread hub cap has its own test, `TestBeamModes_ARefusedHubCapIsNotRead`:
  a bad value in the hub layer also unreads the root's max runs, which the existing test pins as read.
- F7 (differently, see above): `DobbyViewReader.Read` survives a failed hub read;
  `WaitingTask.HubUnread` carries the hold into the view and its lines, with a `TestBuildView` row.
- F8: a failed hub read breaks out of the start loop, logged once per episode through `daemon.hubRead`.
- F9 (differently, see above): `HubSlots` leaves out a run whose owner does not read.
- F12, F13, F14: doc wording.
- Gate repair: the `internal/battencli/cli.go` package doc lines the round left wrapped or over 120 characters
  are rewritten at sentence and clause boundaries.
  Comments only; `go vet ./internal/battencli` passes after it.
- Change description: also updated for the machine key, done runs, the failed hub read and the new test rows.
  `lym loom validate-description` passes.

Verification: `lym gate test` on `internal/{dobbyengine,battencli,hubgeom,configcli,configreg,beamcli}`,
tier 0 and `--tier 1`, both with no failure, run before the gate repair.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `ConfigSpec` doc contradicts itself on the local layer: fixed.
- fix-consistency, LOW, `cli.go` header doc states the hub cap unconditionally: fixed.
- fix-consistency, LOW, template comment omits the machine override: fixed.
- fix-consistency, LOW, `HubSlots` swallows an invalid anchor: fixed.
- fix-proposal, MEDIUM, the view reads ready while a failed hub read holds the starts: fixed.
- fix-proposal, LOW, `cli.go` header doc: fixed, same as fix-consistency's.
- fix-affected-set, LOW, template comment: fixed, same as fix-consistency's.
- fix-affected-set, LOW, `cli.go` header doc: fixed, same as fix-consistency's.

## Disputed

## Deferred

## Rulings
