---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Recorded again and promoted as proposed, with one addition. The new events.jsonl holds no ask-end line, because the installed binary that the run's hooks called (build eee484f0cee9) has no hook-ask-end verb, so the raw recorded call ends are promoted too, as call-ends.jsonl, and a new test reads them through RecordAskEnd."
  - id: F4
    disposition: fixed
---

## Changes

- **F1**, `fda668e29` and `7527416d2`:
  - `events.jsonl` and `transcript.jsonl` of the `hook-capture` case are replaced by the new run's, with ids, paths and one organization id scrubbed.
  - `call-ends.jsonl` is new.
  - `case.yaml` has the new date, version, notes, turn ends and states.
  - The captured row of `TestParseSessionSignals` expects the new lines, the denied write included.
  - `askend_test.go` is new, with `TestRecordAskEnd_EndsTheCapturedAsks`.
    The package's test count rose by it, which `lym gate baseline raise` records with its reason.
  - The doc comment of `TestSmokeTurnsHookCapture` and `docs/research/no-fake-other-modules/shuttle-reed.md` name the kept call ends and the new reader.
  - The change description says the case was recorded again.
- **F4**, `769d0d8e1` and `74a937435`: `claudeengine/doc.go`, and its twins in `docs/overview.md` and the change description,
  say a denied or timed-out call's ask stands until its batch ends.

Red checks:

- `TestRecordAskEnd_EndsTheCapturedAsks`: with the call identity not set and the `PostToolBatch` case removed, both rows failed, reading `ask` as the last signal.
  After the batch row was changed, removing the `PostToolBatch` case alone failed that row.
- The captured row of `TestParseSessionSignals`: with `callIdentity` joining tool and input by a space, it failed on the expected calls.

The recording run:

- The first run failed at Claude's folder-trust screen and kept nothing; the second, run with the parent's leave, passed.
- The second run's package was reported failed because a mail daemon of the test's hub was alive when it ended.
- The kept files are in `.scratch/keep/lym-hook-capture-808774768`, to stay until the run has landed.
- The registry readings of that run say nothing:
  the test searches `~/.claude/sessions`, and the session ran under another config directory.
  `case.yaml` says so, and the earlier recording's registry observation is gone with it.

## Self-check

- fix-code-correctness, MEDIUM, `case.yaml` registry notes claim no entry from a search of the wrong directory: fixed.
- fix-code-consistency, LOW, the change description still said the test ran once: fixed.
- fix-code-consistency, LOW, `docs/overview.md` and the change description's opening still ended a denied call's ask at call end: fixed.
- fix-code-consistency, LOW, two descriptions of the kept files and the corpus readers omit the call ends and `askend_test.go`: fixed.
- fix-proposal, MEDIUM, the registry notes, the same defect as the first line: fixed differently.
  The offered 2.1.296 observation is not carried into the notes, since it does not describe this recording.
- fix-proposal, unrated and taken as LOW, the denied batch row did not depend on the denied call's ask: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

- **F1**: the parent (`ly:orch`, mail #12012) allowed one more run of the same command after the first failed at the trust screen,
  asked for F1 to be deferred if it failed there again, and said not to touch the trust-screen code.
  The run passed, F1 is fixed as above, and the trust-screen code is unchanged.
