---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed two sentences left out the `lym orch rc-on` route and the Remote Control session list, so the text names both, in more than the two sentences asked for."
---

## Changes

- F1, `_lym/landing/summary.md`, `## Design decisions`: replaced the sentence that put the title on the Remote Control session list.
  The new text says that lym names every Remote Control session it starts, and by which routes.
  It says that where the title came from is not known,
  and that the list's entry for a session turned on outside lym is one possible source.
  I did not keep the proposed wording:
  it listed the RC button as the only typed route (`internal/orchcli/remotecontrol.go:182` `turnOnRemoteControlForStrand` is another),
  and it dropped the session list, so a reader could not tell why Remote Control bears on the title.

`lym loom validate-description` passes after the last edit.
No code or test changed, so no test was run or red-checked.
Nothing was committed: the one changed file is a record under `_lym`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the `lym orch rc-on --strand` route was missing: fixed.
- fix-code-consistency, LOW, `_lym/discussion/decision-record.md:15` still gives the old account: deferred (see Deferred).
- fix-proposal, LOW, the Remote Control session list was no longer named: fixed.

## Disputed

## Deferred

- Self-check finding (not a review finding): `_lym/discussion/decision-record.md:15` says the title most likely came from Claude Code's own display,
  such as the Remote Control session list, "which lym does not set".
  lym does set that name for every Remote Control session it starts.
  The record is outside my write surface; the run's parent can replace that sentence.
  Its ruling to change no code is not affected.

## Rulings
