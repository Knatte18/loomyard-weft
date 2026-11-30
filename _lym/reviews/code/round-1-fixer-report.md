---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed `waiting on no gate, lock or verify` is still false while a row's agent runs tests of its own, which records no wait; the line reads `running <row>, no wait recorded` instead. The summary's list of shuttle waits also names `held`, which the proposed list left out."
  - id: F2
    disposition: deferred
    reason: "The cause of the observed divergence cannot be established. The pane and `lym loom status` read the same location, status file and verify marker through the same hook, and the old pane logged no hook result. No code or trailer change rests on evidence."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed sentence reads as if a paused run waits on a resume only without wait text, but the paused branch ignores the activity wait; the help text says a paused run always waits on a resume, as does a blocked or failed run with no wait text."
---

# Fixer report, code round 1

## Changes

- F1, fixed differently: the running fallback in `internal/loomcli/checklist.go` is `no wait recorded`, in the constant (now `checklistNoWaitNoted`), the `checklist` help text, the `checklistWaitLine` doc comment, the expectations in `internal/loomcli/checklist_test.go` and `_lym/landing/summary.md`.
  The proposed wording was applied first and then replaced after the self-check.
  The summary no longer claims the hook covers every wait `lym loom status` knows of.
- F3: the failed-read branch collapses the error's whitespace to single spaces, with a `TestRenderChecklist` row holding a newline.
- F4, fixed differently: the help text names the failed-read form and the resume forms.

- Gate repair: the `checklistWaitLine` doc comment lines the round added are one sentence per line, with the same meaning.

Commits: `52a4d94d2` (F1, F3, F4), `03b9d8fe2` (self-check) and the gate repair `8804ed627`.
`lym gate test ./internal/loomcli` passed after each (tier0: 0 failed), and `lym loom validate-description` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (summary's shuttle waits omit `held`): fixed as proposed.
- fix-proposal, MEDIUM ("no gate" is false while an agent runs a gate test): fixed as proposed, with the line `no wait recorded`.
- fix-proposal, LOW (summary omits `held`): fixed as proposed, the same change as the fix-consistency finding.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

- F2: what was traced.
  - Inputs: `checklistCmd` and `arm` both resolve the location with `lymcwd.Resolve`, both read the self run's `shedrun.StatusFile`, and both build the hook with `reviewWaitingFor`, which derives the verify marker path itself. No divergence found.
  - Stale build: the pane's `statuspane.Pane.Run` re-execs onto a replaced binary, and the archived traces of the observed run (`decision-add-no-push-wait`) show its `loom checklist` process doing so, including at 2026-11-30T07:47:19, during the verify that started at 07:47:04.
  - Hook error: the old pane dropped it without logging, so the traces cannot show whether one occurred. A persistent marker-read error would also have reached the status verb's hook. `writeMarker` is not atomic, so a transient partial read is possible but unshown.
  - Effect: the `Root-Cause:` trailer of `b8725e171` still describes only the rendering branches, and no new trailer names a cause. If the pane's hook returned an empty note during a verify, the line now reads `running Finalize, no wait recorded`; a hook error now reads `wait unreadable: <error>`, which would show the cause on a recurrence.

## Rulings

None.
