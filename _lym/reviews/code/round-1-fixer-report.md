---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The review's fix also asks the Burler review and fix died paths, MasterDiedError and the weaver strand verdict to carry DeathCause. burlerengine.Half (internal/burlerengine/engine.go:73) holds no DeathCause, so that needs new fields and plumbing across burlerengine, websterengine and weaverengine. I fixed the Bouncer judge, the one producer that already holds the shuttle Result, and recorded the rest as left out on purpose in the change description's What changes section, which the review's fix allows."
  - id: F3
    disposition: disputed
    ground: premise false
    rebuttal: "The finding rests on a line printed by an earlier start staying visible after relaunchUnderAccount restarts the session. reed's relaunch creates a new own-window pane and kills the previous one, then binds the strand to the new pane, so CapturePane(guid) reads a fresh pane with no earlier text."
    evidence:
      - internal/reedengine/spawn.go:98
      - internal/reedengine/spawn.go:99
      - internal/reedengine/spawn.go:105
      - internal/reedengine/spawn.go:113
      - internal/reedengine/hold.go:121
      - internal/shuttleengine/accountrelaunch.go:342
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

Each finding is its own commit; F2 has two commits.

- F1, `2a9b0e604`: `replacedPathLine` in `internal/tenting/replacedline.go` opens with the `Program` constant.
  Its doc comment now says the line opens with `Program`, after `HostCommand` when lym mounts tenter, and that the white-space-free match tolerates that.
  Red-checked through `TestRun_Wait_Classification` in `internal/shuttleengine`, run through `lym gate test`:
  with the constant's text replaced, the login-replaced row failed on `DeathCause = ""; want "login-replaced"`.
- F6, `95b988136`: `endedOnLoginReplaced` logs a failed pane capture with `logger.Warn`, same message and fields.
- F5, `9107b9449`: both new `TestRun_Wait_Classification` rows open their capture with `lym tenter: `.
- F2, `0160f0054` and `ca170b13d`:
  - `judgeDiedError` wraps `ErrAgentDiedOnLoginReplaced` beside `ErrAgentDied` when `result.DeathCause` is `DeathCauseLoginReplaced`.
  - It moved from `internal/shedadapters/bouncer.go` to the new `internal/shedadapters/bouncerdied.go`, because the added case put `bouncer.go` past its length ratchet of 2412.
  - The ratchet entry in `cmd/lym/filelength_test.go` fell to 2398, the file's new length.
  - The died-judge test gained a `DiedOnLoginReplaced` row.
  - The package doc names the judge's wrapping.
  - The change description (`_lym/landing/summary.md`) says which producers are left out; `lym loom validate-description` passes.
  - Red-checked through `TestBouncer_JudgeCall_ADiedJudgeIsAnInfrastructureFailure`, run through `lym gate test`:
    with the login-replaced case broken, the `DiedOnLoginReplaced` row failed because the error held no login cause.
- Green: `lym gate test --guards` over `internal/tenting`, `internal/shuttleengine`, `internal/shedadapters` and `cmd/lym` passed, and again over `internal/shedadapters` after the doc edit.
- `lym loom lint-comments --base HEAD` reports ok.

F4 is a `decision`-class finding held by the parent, so this report leaves it out.

## Self-check

- fix-code-correctness: returned a report with no findings.
- fix-code-consistency, LOW: the package doc did not say the Bouncer judge wraps the cause; fixed, `ca170b13d`.
- fix-proposal: returned a report with no findings.

## Disputed

- F3, ground `premise false`: reed's relaunch builds a new pane and kills the old one (`internal/reedengine/spawn.go:98-105`, called from `RelaunchStrand` at `internal/reedengine/hold.go:121`), so an end line printed before the relaunch is not on the pane the death capture reads.
  The strand's session is also started by `relaunchUnderAccount` through that call (`internal/shuttleengine/accountrelaunch.go:342`).

## Deferred

None.

## Rulings

None.
