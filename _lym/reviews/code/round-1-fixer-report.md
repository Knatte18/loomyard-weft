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
  - id: F6
    disposition: fixed-differently
    reason: "The blast radius word is `windowing`, not the proposed `windows`, which reads as the Windows platform; the same change set uses Windows in that sense (internal/machinecli/start_integration_test.go build line and header), and the line names what breaks."
  - id: F7
    disposition: fixed
---

# Round 1 fixer report

## Changes

Commit `6f3a3d656` (F1 to F5):

- F1: `awaitNoProcessIn` in `internal/machinecli/start_integration_test.go` waits until no process works in the hub, on both rows.
  It resolves the hub path's symlinks first, since `/proc` reports a resolved working directory.
  `cmd/lym/tierpurity_test.go` admits the file in `allowedTmuxkitOutsideTmuxTier`.
  The fix's unverified entry shape was read there: `scankit.Entry` with `Key` and `Why`.
- F2: the test records the pid each window opened with, keyed by title, and compares each hand-off's pid with it.
- F3: `kdekit.Opener` moved into the test as `recordedSessionOpener`.
  The kit's package doc and `docs/overview.md` no longer describe an opener.
  The change description, which named `Opener`, was updated to match; it is not part of the commit.
- F4: the recording test requires the Plasma and KWin versions.
- F5: `kdekit.SessionOf` answers from a given recording, and the recording test cuts `qdbus6` and `KDE_SESSION_VERSION`.

Commit `b20382e58` (F7):

- F7: the `internal/kwinplace/prelaunch.go` header names a desktop session's facts.

No commit (a run record):

- F6, fixed differently: `**Blast radius:** windowing` in the change description.
  The proposed `windows` was not used, for the reason in the frontmatter.
  `lym loom validate-description` was run after the last edit.

Checks: `lym gate test --tier 0 --tier 1` over `./internal/machinecli`, `./internal/testkit/kdekit` and `./cmd/lym` passed,
and its logs show both rows of the hand-off test, the recording test and the tier purity test ran.
`go vet ./internal/kwinplace` passed after the F7 header edit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: LOW, `Blast radius: windows` reads as the Windows platform: fixed with an own change, `windowing`, since the lens's `terminals` leaves out window placement.
- fix-affected-set: no findings.
  It noted, as out of scope, that `internal/reedcli/placewindowchild_integration_test.go` also calls `kwinplace.Spawn`; the branch does not change that file, and neither the lens nor this fixer checked whether it waits for its child to exit.

## Disputed

## Deferred

## Rulings
