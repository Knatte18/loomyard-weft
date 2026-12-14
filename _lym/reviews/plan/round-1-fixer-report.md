---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The three rows are added, but card 7 keeps resume beside the circling forms, since circling only records the decision and resume applies it (internal/loomcli/resume.go:222-241). Which circling actions a halt offers is decided in viewcli (circlingActions): both for review and budget escalations and for an operator-step halt awaiting at a Bouncer row, accept alone at a blocked Finalize, where continue is refused (internal/loomcli/circling.go:483-485)."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The mechanism is as proposed. The panel-request assertion sits in TestRun's kept-identity subtest, since the first subtest has no kept-identity server. Flight keys also carry the hub's shortname, since one server serves many hubs."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "sshHome is not moved: it spawns ssh, and a testkit kit may not import os/exec (internal/testkit/enforcement_test.go:22-30). Only the spawn-free isolated-ssh wrapper moves to internal/testkit/sshkit, and the viewcli test writes the default public key under its own HOME."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The check is against the run's latest ask while it is open, not the latest open ask: the verb answers only the record's last ask (internal/burlerengine/parentreview.go:528-538), so an older open ask stays unanswerable once a newer one has ended."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "Exiting on the first return without an exec would also exit when a second deploy landed during the closing wait, since the watcher then sees the newest binary only once (internal/selfexec/selfexec.go:114-131). Card 7 calls CheckBinary once more at the next wake and exits on the second such return."
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed
---

# Plan review round 1 — fixer report

`lym loom validate-plan` passes after the last edit, with informational findings only.
No test ran and no test was red-checked: the round changes plan text alone.

## Changes

- Card 7: circling and goto actions; findings form with several findings and severities; answer only on the latest ask; per-hub flight and lifecycle keys with a busy refusal; outcomes seeded into a re-exec'd server; stop and replaced-binary exits; more session variables, with `gaterun.ChildMarkerPrefix` exported; `hubview.ViewWhy`; skip variables in `startBuiltServer`; tests updated to match.
- Card 8: `autonomy` and `tenting` keys, the busy refusal, an unreadable config file instead of written bytes, `ViewWhy`.
- Card 9: switch keys; the farm record left by the real pairing; `internal/testkit/sshkit`; `TestValidateLayouts`; unreadable config file.
- Card 10: `pairteardown`'s `RunListing.ReadPushed` supplies a run owned elsewhere with the pushed child, park mark and landing flag; no notices for such a run; the owner refusal narrowed to the halt item's actions.
- Card 11: `State.DevPort` and `ServingPort`; dev paths kept across a dev-mode serve; the 403 swap; a dev-mode subtest.
- Cards 4 and 6: package docs moved to the list that matches the change; card 4 drops the unreachable skips.
- Overview: the two shared test decisions rewritten.

## Self-check

- fix-consistency, MEDIUM, `begin` key lacks the hub: fixed.
- fix-consistency, LOW, card 8 Uses lacks `ViewWhy`: fixed.
- fix-proposal, BLOCKING, second deploy during the closing wait ends the server: fixed (F17's entry).
- fix-claims, MEDIUM, `circling continue` offered at a blocked Finalize: fixed.
- fix-claims, LOW, `resume` named as refusing at Finalize: fixed.
- fix-claims, MEDIUM, second deploy during the closing wait: fixed, same as fix-proposal's.
- fix-claims, MEDIUM, `begin` key lacks the hub: fixed, same as fix-consistency's.
- fix-claims, LOW, farm run variables missing from `sessionEnvNames`: fixed.
- fix-affected-set, LOW, operator-only review escalations offer no circling forms: fixed.
- fix-affected-set, LOW, search sentence broader than the list: fixed.

## Observations outside the review's findings

- Each panel reloads on the refresh interval and swaps its whole content (`internal/hubview/templates/frame.html`), so a half-typed decision or findings form in the inbox is lost at the next refresh.
  No card says how a form survives a refresh.
- `goto` leaves a run paused, so its item leaves the inbox and the view offers no resume for it; card 7's docs say so.

## Disputed

## Deferred

## Rulings
