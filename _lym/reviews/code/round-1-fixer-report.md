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
    disposition: fixed
---

# Fixer report, code review round 1

All findings are fixed as proposed.

## What changed

- **F1:** `startTempDir` (`internal/tenting/tenting.go`) takes the calling session's own `TMPDIR` inside a tent,
  and `forAgent` uses it for the `tmpdir` placeholder and `TempDir`.
  The comments on `ForAgent`, `CodeRunConfinement`, `AgentConfinement` and `codeRunConfinement` say so.
  `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` now has the nested code write a program into `$TMPDIR` and run it.
  The fact the fix left unverified, that the extended test fails on the present code, holds with one addition to the proposed test:
  the nested start needs a session owner apart from the session's.
- **F2:** `operatorLaunchInTenter` refuses a start from inside a tent while the switch is on.
  `TestOperatorLaunchInTenter` asserts it, and the command's help, the package doc and `docs/overview.md` state it.
  The present behaviour the fix left unverified is what the red check showed: with the refusal disabled, the start resolved a confinement and returned no error.
- **F3:** the claim is narrowed at every site the finding lists, and the two research entries keep the same words.
- **F4:** comments in `grants.yaml` and the To do section of the change description require an ordinary approval.
- **F5:** `emptyAccountDir` makes a new directory at each call with `os.MkdirTemp`, under the directory F1 picks.
- **F6:** the Claude engine's package doc states the in-tent exception and the rm guard directory.

## Red checks

- `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` (tier1), with the in-tent branch of `startTempDir` disabled.
  It first passed, because both starts had the same session owner and so the same fallback directory.
  With a separate owner it failed: `build: Permission denied`, and `built.txt` was missing.
- `TestOperatorLaunchInTenter` (tier1), with the refusal disabled: it failed at the in-tent assertion, which got a confined launch and no error.

Both pass with the code restored.

## Not verified

Whether a later step of a real gate call in a live session meets another refusal. No live tented gate call was run.

## Self-check

- fix-code-consistency, MEDIUM, `internal/shuttleengine/doc.go` temp directory lifetime: fixed.
- fix-code-consistency, LOW, `tentConfinement` comment in `internal/shuttleengine/tentaccount.go`: fixed.
- fix-code-consistency, LOW, `internal/claudecli/doc.go` lacks the in-tent refusal: fixed.
- fix-code-consistency, LOW, `ForAgent` failure condition in `internal/tenting/tenting.go`: fixed.
- fix-code-correctness: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
