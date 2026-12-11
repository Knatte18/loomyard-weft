---
round: 1
focus:
  - "Answer key: the record's `Added after Discussion` decision supersedes the Goal's changed-paths and per-caller design. Measure the diff against the decision, and settle whether it covers every point of it: dobby tick, content comparison, machine-local record under .lym/, prime orch, once per change, and only a test for the SpawnDetachedPush half."
  - "internal/dobbyengine/loop.go `tick` and tenterpolicy.go `watchTenterPolicy`: which earlier returns or states (scheduling off, hibernation, pause, a failing earlier step) keep the watch from running, whether `Deps.Notice` as the prime's wiring fills it reaches the prime orch and reports a failed delivery, and what happens when it is nil or no orch is live."
  - "tenterpolicy.go once-per-change: can the state record lose or rewind `State.TenterPolicy` (other writers of the same file, whole-state writes from a held copy, a re-exec, an older binary), and can a notice be posted but not recorded or recorded but never delivered?"
  - "tenterpolicy.go baseline: for the first read, a policy changed while no digest was recorded or while the dobby was down, the tenting switch turned off and on again, and a change reverted to the approved content, settle whether the orch is told exactly when an approval is due."
  - "internal/tenting/tenting.go `PolicyFingerprint`: does the set of content it hashes match what tenter itself approves and what lym reads from the config directory (linked config directory, link to a directory, editor or temp files, unreadable or half-written files during a pull)? Check its doc comment's claims against `filepath.WalkDir` behaviour."
  - "internal/beamcli/dobbyprime.go `hubTenterPolicy`: do the tenting switch read, the config directory and the approval command in `ChangeLine` agree with what `Runner.checkTenterStart` in internal/shuttleengine/tenter.go reads and prints? Also check the line's and docs' claim that the change came from a pull and that the next launch or restart is refused, including after a local edit or an already approved change."
  - "Documentation reach: do any package docs, comments or docs files that describe when a `_tenter/` change is detected, what the prime dobby alone does, or what the dobby state record holds now disagree with the diff?"
---

Seed focus for round 1, set from the decision record and the two commits since 6ee0988. No finding has been judged.
