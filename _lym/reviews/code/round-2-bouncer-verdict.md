---
verdict: CONTINUE
rationale: "Round 2 carries one BLOCKING finding (F9, class decision: the revived line runs from a launch script under the anchor's .lym that a tented process can rewrite), so the loop has not converged. F8 (MEDIUM consistency) also stays open. No finding was relabelled. Both focus departures are ratified."
---

## Decision

The latest round carries a BLOCKING finding, F9, so the decision rule gives `CONTINUE`.
F9 is new in this round and its class is `decision`, not `design`.
It asks the run's parent to choose between accepting the gap, with a statement in the change description and a board note, and closing it in this task.

F8 carries the earlier F3 under the key `unconfined-strands-tented-after-revival`.
It is MEDIUM `consistency`, so it is not gating by itself.
Its fix is in `_lym/landing/summary.md`.

The review marks F1, F2, F4, F5, F6 and F7 resolved.
For F5 it notes that the wiring in `reedcli`, `areacli` and `battencli` remains untested.

No finding's class or severity was relabelled.

## Focus departures

- Tenter policy and the end steps of an opened session: ratified.
  The reviewer states that the hub's Bolt checkout holds no `_tenter` directory, so the policy's grants could not be read.
  The review reports that the ruling `arbiter-r1-7b10b5` accepts that these steps run inside tenter.
  Whether the marker write and `lym reed remove --detach` succeed there remains unsettled.
- Engine line builders and refused characters: ratified.
  The reviewer read the `claudeengine` builders only and says so.
  The unread builders are put into the round-3 focus.
