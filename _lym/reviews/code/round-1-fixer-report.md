---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Fixer-report, code review round 1

## Changes

- F1, commits `74166c3fc` and `aba00c151`: `Serve` in `internal/areaengine/protocol.go` now retries a transient accept error.
  `isTransientAcceptError` treats a timeout `net.Error` and `EMFILE`, `ENFILE`, `ECONNABORTED`, `ENOBUFS` and `ENOMEM` as transient.
  The loop logs the first failure of an episode through `logger.Episode`, waits `acceptRetryDelay` or ends on `ctx.Done`, and continues; any other error is still returned.
  No test added, as the review asks.
  The second commit rewraps a doc comment the comment lint flagged.
- F2, commit `3ffcd8e80`: `Attach` in `internal/areacli/attach.go` no longer computes the area root from `os.TempDir`.
  It passes the hub key as the `--socket` value, and `becomeAttachClient` joins it with `answer.TmuxSocketDir`, so the socket lies in the directory the extra `RESOLVE_UNIX` rule grants.
  Confirmed against `internal/areaengine/attach_linux.go:91` and `internal/areaengine/supervisor.go:203`.
  The `--socket` flag usage and the `attachTarget.socket` comment now say the value is a file name.
  `tmuxDirPrefix` stays, since `internal/areacli/geometry.go` uses it.

`go vet` passes on `./internal/areaengine` and `./internal/areacli`, and `lym loom lint-comments` is clean.
No test was added or changed, so nothing was red-checked.
The tiered gate was not run: no change to a test, and the existing tier2 `TestArea` needs a real user bus.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set, LOW: `internal/creelengine/server.go:246` has its own accept loop the fix did not touch; the lens did not read it.
  Disposition: disputed, premise false, since F1's premise is `Serve`'s accept loop in the area supervisor and the creel server is another component the review did not examine.
  Any change there is outside this finding and goes to the parent as a possible follow-up.

## Disputed

- fork finding of fix-affected-set on `internal/creelengine/server.go:246`: ground `premise false`.
  The review's F1 concerns `internal/areaengine/protocol.go` only, and the lens itself did not read the creelengine loop to establish a defect there.

## Deferred

None.

## Rulings

None.
