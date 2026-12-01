---
dispositions:
  - id: F20
    disposition: deferred
    reason: "Recording the area-scope cgroup lines needs systemd-run --user, which this session refuses, and a real exited-child ` (deleted)` scope; the recording is the operator's to make. Choice 2 (accepting the gap) needs an added decision entry that only the parent can record."
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
---

## Changes

- F21: added the subtest `NoAreaFileWithAProcessInAScopeOfTheKeyIsOn` to `TestAreaOff` in `internal/hubregistry/area_test.go`, before `AreaFilePresentIsOn`.
  Its pane-scope line for `lym-hub-a54b0b42` is hand-written, under the same ruling as F20's constants; it is to be replaced by a recording once F20 is settled.
  Red-check: with `areaOff` returning `true, nil`, `lym gate test ./internal/hubregistry -- -run TestAreaOff` failed the subtest with `AreaOff() = true, <nil>; want false, nil`; the code is restored.
- F22: moved `TestHubDirectoryRecordsRepository` into `internal/creelcli/cli_test.go` and removed the `gitkit` import from `hubdirectory_test.go`.
  The `cli_test.go` file header now names the moved test.
  The moved test passes under `lym gate test --tier 1`, and the tier0 run of both packages passed.
  It moved unchanged, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW: the F21 pane-scope line is hand-written like F20's constants; fixed differently by leaving it, as the review's own `fix` accepts until F20 is settled.
- fix-proposal, LOW: the `cli_test.go` header did not name the moved test; fixed by adding a header line.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

F20: the recording needs `systemd-run --user`, which this session refuses.
The parent or operator records the lines, or records an added decision entry that admits the hand-written constants until an area boots.

## Rulings

None.
