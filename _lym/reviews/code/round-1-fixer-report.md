---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed sentence says a successful landing sends a landed line under stops, but with beam.land_notice on the watch owes none and the landing notice reports it (internal/dobbyengine/runwatch.go, the watch.LandNotice check), and under rows the landed line goes too. The text written names both settings and also replaces \"A task run lands with no orch turn\", which the line contradicts."
  - id: F4
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`internal/dobbyengine/runwatch_test.go`): added the `APausedLandingPostsItsLine` row to `TestRunWatch`.
  With `runfsm.Paused` taken out of `watchStop` it was the one failing row (`lines posted = []`); the arm was then restored.
- **F2** (`internal/dobbyengine/runwatch_test.go`, `_lym/landing/summary.md`): deleted the `AHaltedLandingPostsItsLine` row and replaced its Tests bullet with one for the paused row.
  The removal carries a `Loosened-Check` trailer.
- **F3** (`contracts/orchrole/orch-role.md`, After landing): fixed differently.
  The passage now says a landing is reported by the `landed` watch line under `stops` or `rows`, or by the landing notice with `beam.land_notice` on, that the report asks for nothing, and that a records-stop line comes besides.
- **F4** (`_lym/landing/summary.md`): blast radius is `orch`.

Commits: `b41d7dde6` (F1, F2, F4), `e6c0030c5` and `08185b925` (F3).
`lym gate test ./internal/dobbyengine` passed (737 of 737, tier0).
`./contracts/orchrole` holds no tier0 test, so no test ran for the contract text.
`lym loom validate-description` is ok after the last summary edit.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, MEDIUM, "at most one line" does not hold under `rows`: fixed, the bound is gone (`08185b925`).
- fix-consistency, MEDIUM, "at most one line … asks for nothing" does not hold for a motif run's Sketch line: fixed by the same change; the motif bullet below keeps that line's handling.
- fix-affected-set, LOW, the same bound for motif runs and for a `beam.land_notice` first read after Land: fixed by the same change.
  In that late-read case both the watch line and the landing notice can still go out; the text describes the setting read ahead of Land and does not spell this case out.
- fix-affected-set, LOW, the summary's Design decisions omit the After landing change: fixed, one bullet added.

Noted by a fork outside its lens and left unchanged, since it predates this round: the "Only these reach you" list under Notices does not name the ordinary landing notice.

## Disputed

None.

## Deferred

None.

## Rulings

None.
