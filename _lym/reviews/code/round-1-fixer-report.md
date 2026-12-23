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

# Fixer report, round 1

## Changes

- **F1:** `socketPeer` keeps why it could not be read, and `exitedPeerRefusal` refuses such a peer, so the lease and the repin refuse it again.
  `lymnet/farmlisten/doc.go`, `pattern/PATTERN-gate-farm.md` and the change description say so.
  No test added, as the finding says: no test seam makes the socket option fail.
- **F2:** the change description's `## To check by hand` now says what the verify gate's tier run left out, with the two calls.
  I ran both after the F1 to F5 fixes, before the self-check follow-ups: 18 passed in `cmd/lym` and 35 in `internal/gatecli`, with no failure and no skip.
  That the tier run passed rests on the review's account.
- **F3:** the doc line on `ServerPanes.Bindings` is deleted.
- **F4:** `CategoryConfinement` is removed, with its branches, test rows and pattern bullet; the retired creel key is classified `CategoryGuard`.
  The finding's unverified point is checked: with the way forward dropped from `ValidateWorktree`,
  `TestValidateLocal/worktree_refuses_an_executable_key` ran and failed on the moved assertion.
  The commit carries a `Loosened-Check` line for the removed rows.
- **F5:** the comments in `proc` and `claudeengine` speak of another PID namespace.
  Beyond the sites the finding names, this covers the `PIDInNamespace` comment in `internal/proc/proc_linux.go`
  and the header, identifiers and skip message of `resume_linux_test.go`.
  `TestClaude_HolderInAnotherPIDNamespace` ran and passed after the rename; its assertions are unchanged.

Seen and left as they are, outside F5's locations: the wording "confined session" also stands in `reedengine`, `lymdirs`,
`netdirs`, `standalonestate`, `internal/fabricengine/remoteonly.go` and `pattern/PATTERN-lym-files.md`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the `confined` spec name in `layers_test.go`: fixed (renamed `sourced`).
- fix-code-consistency, LOW, confinement wording left in `resume_linux_test.go`: fixed.
- fix-code-consistency, LOW, `farmlisten/doc.go` reading as if an exited caller's repin is served: fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
