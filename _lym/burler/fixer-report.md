---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "boardengine.BoardFileRel() (internal/boardengine/store.go) already returns boardFile, so run.go calls it and no new exported constant was added; the loopback host and token parameter constants are as proposed."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "A task edit sends depends_on only when it differs from what the form was filled with, not always, so that it agrees with F20; a cleared list is still sent as []. ApplyPatch was read (internal/boardengine/task.go) and does clear the list on an empty array, and a server row pins it. The field is hidden for a note on edit as well as on create."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed-differently
    reason: "The comparison is against the editDefaults captured when the edit started, not those of the entry as it is at submit. After a stale refusal the shown entry is the other writer's, and comparing against it would send the untouched fields' old values back over that writer's change."
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
---

# Fixer report

## Changes

Commits:

- `baffdd17c`: F1, F3, F4, F5, F8, F9, F10, F11, F12, F13, F14, F15, F17, F20, F21, F22, F23, F24, F25
- `5807f0911`: F2, F6, F16, F18
- `3157f4bda`: F7
- `22680912b`: F19

By finding:

- F1: an event less than `watchFloor` after the last read waits out the rest; new row `FileEventsKeepTheFloor`; `FileWatchWakesWaitingPoll` advances the clock past the floor; `PATTERN-daemon-wakeups` states the floor on events.
- F2, F18: `startDetached` logs the opener's exit; `startOpener` is back in `opener_linux.go` and `opener_windows.go`, each logging its spawn; `openerArgs` is gone.
- F3 (differently): `run.go` uses `BoardFileRel()`; `loopbackHost` and `tokenParam` are named once.
- F4: the revision is read before the view.
- F5: a live refresh keeps a held revision only for an entry with a draft.
- F6: the server's stdout goes to the log; the spawn is split into `startServerProcess` so `TestServerStartupFailureReachesTheLog` can start a built binary.
- F7: `board.html` pinned to LF.
- F8: the page sends `after` on every poll after the first answer, and the server holds an empty `after`.
- F9: a refused create with a null entry only shows the message; one with an existing entry shows it below the create form.
- F10 (differently): `ViewEntry.DependsOn`, prefilled and clearable.
- F11: only a successful create or edit drops the draft.
- F12: focus and selection are restored after a rebuild.
- F13: an unknown top-level key is a 400 naming the four keys.
- F14, F15, F16, F17: the listed rows. The `productionOpenDeps` row runs in tier0 over a location with no git hub, which the review had left unverified. The unreadable-anchor row breaks the marker from inside the content hook, since a beam whose anchor is unreadable earlier is never listed.
- F19: five seconds and fifty seconds.
- F20 (differently): an edit sends only the fields the operator changed.
- F21, F22: the success answer carries `warning`, shown as text; a saved write that cannot be read back answers 200. A create with a warning keeps its form open so the warning is visible.
- F23: create refuses a kind other than task or note; edit refuses a project.
- F24: a project group shows its brief and labels.
- F25: the list item ends with a comma.

## Verification

`lym gate test --tier 0 --tier 1 ./internal/boardserve ./internal/boardcli ./internal/boardengine ./internal/fabricengine --guards` passed with no failures.
`go vet` of the changed packages passes, and `GOOS=windows go vet ./internal/boardcli ./internal/boardserve` passes.

The JavaScript in `board.html` was not run: the repository has no JavaScript runtime.
The page changes (F5, F8 to F12, F20 to F22, F24) are checked by reading only.

## Observed, outside the findings

The page keys the create form's draft and message as `create`, so an entry whose slug is `create` shares them.
It was not changed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
